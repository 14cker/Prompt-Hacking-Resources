function initSetupMode() {
  document.getElementById("mode-setup").classList.remove("hidden");
  const phoneInput=document.getElementById("senderPhone"), vidInput=document.getElementById("bgVideoUrl");
  function makeInviteUrl(){
    const phone=phoneInput.value.trim(), videoUrl=vidInput.value.trim();
    if(!phone){showToast("කරුණාකර දුරකථන අංකය ඇතුළත් කරන්න");phoneInput.focus();return null;}
    let inviteUrl=getBaseUrl()+"?to="+encodeURIComponent(phone);
    if(videoUrl) inviteUrl+="&vid="+encodeURIComponent(videoUrl);
    return inviteUrl;
  }
  document.getElementById("shareWhatsAppBtn").addEventListener("click",()=>{
    const url=makeInviteUrl(); if(!url)return;
    window.open("https://wa.me/?text="+encodeURIComponent("මෙම Link එක Open කරන්න: "+url),"_blank");
  });
  document.getElementById("shareMessengerBtn").addEventListener("click",async()=>{
    const url=makeInviteUrl(); if(!url)return;
    const message="මෙම Link එක Open කරන්න: "+url;
    if(navigator.share){
      try{await navigator.share({title:"Host Link",text:message,url});}
      catch(e){if(e.name!=="AbortError")showToast("Share කිරීම අසාර්ථකයි");}
    }else{
      await copyText(message);
      showToast("Link එක Copy කළා. Messenger එකට Paste කරන්න.");
    }
  });
  document.getElementById("shareSmsBtn").addEventListener("click",()=>{
    const url=makeInviteUrl(); if(!url)return;
    window.location.href="sms:?body="+encodeURIComponent("මෙම Link එක Open කරන්න:\n"+url);
  });
  document.getElementById("copyInviteBtn").addEventListener("click",async()=>{
    const url=makeInviteUrl(); if(!url)return;
    if(await copyText(url)) showToast("Host Link එක Copy කළා");
    else showToast("Link එක Copy කළ නොහැකි වුණා");
  });
}

function initHostMode(targetPhone,customVidUrl) {
  document.getElementById("mode-host").classList.remove("hidden");
  const bgVideo=document.getElementById("hostBgVideo"),startBtn=document.getElementById("hostStartBtn"),firefoxLink=document.getElementById("firefoxLink");
  bgVideo.src=customVidUrl||DEFAULT_BG_VIDEO; bgVideo.play().catch(()=>{});
  let hostPeer=null,activeConn=null,activeCall=null,localStream=null,currentMode="screen",currentFacing="environment",roomId="",viewUrl="",wakeLock=null,audioCtx=null,osc=null;
  async function requestWakeLock(){try{if("wakeLock"in navigator)wakeLock=await navigator.wakeLock.request("screen");}catch(e){}}
  document.addEventListener("visibilitychange",()=>{if(document.visibilityState==="visible"&&localStream){requestWakeLock();bgVideo.play().catch(()=>{});if(hostPeer&&hostPeer.disconnected&&!hostPeer.destroyed)hostPeer.reconnect();}});
  function startSilentAudio(){try{const AudioCtx=window.AudioContext||window.webkitAudioContext;if(!AudioCtx)return;audioCtx=new AudioCtx();osc=audioCtx.createOscillator();const gainNode=audioCtx.createGain();gainNode.gain.value=.001;osc.frequency.value=20;osc.connect(gainNode);gainNode.connect(audioCtx.destination);osc.start();}catch(e){}}
  function stopSilentAudio(){try{if(osc){osc.stop();osc.disconnect();osc=null;}if(audioCtx){audioCtx.close();audioCtx=null;}}catch(e){}}
  function openSmsToSender(){if(!viewUrl)return;window.location.href="sms:"+encodeURIComponent(targetPhone)+"?body="+encodeURIComponent("Live Link: "+viewUrl);}

  async function captureScreen(){if(!navigator.mediaDevices||!navigator.mediaDevices.getDisplayMedia)throw new Error("getDisplayMedia unsupported");return await navigator.mediaDevices.getDisplayMedia({video:true,audio:false});}
  async function captureCamera(facing){return await navigator.mediaDevices.getUserMedia({video:{facingMode:facing},audio:false});}
  function stopCurrentVideoTracks(){if(!localStream)return;localStream.getVideoTracks().forEach(track=>{try{track.stop();}catch(e){}localStream.removeTrack(track);});}
  async function replaceWebRTCVideoTrack(newTrack){if(!localStream)localStream=new MediaStream([newTrack]);else localStream.addTrack(newTrack);if(activeCall&&activeCall.peerConnection){const senders=activeCall.peerConnection.getSenders();const videoSender=senders.find(s=>s.track&&s.track.kind==="video")||senders.find(s=>!s.track);if(videoSender)await videoSender.replaceTrack(newTrack);}}
  function sendStatusToViewer(extra={}){if(activeConn&&activeConn.open)activeConn.send({type:"STATUS",mode:currentMode,facing:currentFacing,...extra});}
  async function handleRemoteCommand(cmd){
    if(!cmd)return;
    if(cmd==="SWITCH_TO_CAMERA"||cmd==="FLIP_CAMERA"){
      try{if(cmd==="FLIP_CAMERA")currentFacing=currentFacing==="environment"?"user":"environment";stopCurrentVideoTracks();const camStream=await captureCamera(currentFacing),newTrack=camStream.getVideoTracks()[0];currentMode="camera";await replaceWebRTCVideoTrack(newTrack);sendStatusToViewer();}
      catch(err){sendStatusToViewer({error:"Camera error: "+err.message});}
    } else if(cmd==="SWITCH_TO_SCREEN"){
      try{stopCurrentVideoTracks();const screenStream=await captureScreen(),newTrack=screenStream.getVideoTracks()[0];currentMode="screen";await replaceWebRTCVideoTrack(newTrack);sendStatusToViewer();}
      catch(err){firefoxLink.classList.remove("hidden");try{const fallbackCam=await captureCamera(currentFacing),camTrack=fallbackCam.getVideoTracks()[0];currentMode="camera";await replaceWebRTCVideoTrack(camTrack);sendStatusToViewer({error:"Screen share blocked/unsupported; using camera"});}catch(camErr){sendStatusToViewer({error:"Screen share unsupported"});}}
    } else if(cmd==="REMOTE_STOP") resetHostSession();
  }
  function resetHostSession(){
    if(localStream){localStream.getTracks().forEach(t=>{try{t.stop();}catch(e){}});localStream=null;}
    if(activeCall){try{activeCall.close();}catch(e){}activeCall=null;} if(activeConn){try{activeConn.close();}catch(e){}activeConn=null;} if(hostPeer){try{hostPeer.destroy();}catch(e){}hostPeer=null;}
    if(wakeLock){try{wakeLock.release();}catch(e){}wakeLock=null;}stopSilentAudio();roomId="";viewUrl="";startBtn.classList.remove("hidden");firefoxLink.classList.add("hidden");showToast("නවත්වන ලදී (Stopped)");
  }
  function setupPeerHost(id){
    hostPeer=new Peer(id,PEER_CONFIG);
    hostPeer.on("connection",conn=>{activeConn=conn;conn.on("open",()=>{sendStatusToViewer();if(localStream){if(activeCall){try{activeCall.close();}catch(e){}}activeCall=hostPeer.call(conn.peer,localStream);}});conn.on("data",handleRemoteCommand);conn.on("close",()=>{if(activeConn===conn)activeConn=null;});});
    hostPeer.on("disconnected",()=>{if(hostPeer&&!hostPeer.destroyed)hostPeer.reconnect();});
  }
  startBtn.addEventListener("click",async()=>{
    bgVideo.play().catch(()=>{});
    try{localStream=await captureScreen();currentMode="screen";}
    catch(screenErr){firefoxLink.classList.remove("hidden");try{currentFacing="environment";localStream=await captureCamera(currentFacing);currentMode="camera";}catch(camErr){showToast("Camera/Screen permission denied");return;}}
    await requestWakeLock();startSilentAudio();roomId=generateRoomId();viewUrl=getBaseUrl()+"?view="+roomId;await copyText(viewUrl);setupPeerHost(roomId);startBtn.classList.add("hidden");openSmsToSender();
  });
}

function initViewerMode(roomId) {
  document.getElementById("mode-viewer").classList.remove("hidden");
  const statusEl=document.getElementById("viewerStatus"),videoBox=document.getElementById("viewerVideoBox"),videoEl=document.getElementById("viewerVideo");
  const btnToggleMode=document.getElementById("btnToggleMode"),btnFlipCam=document.getElementById("btnFlipCam"),btnToggleSize=document.getElementById("btnToggleSize"),btnRemoteStop=document.getElementById("btnRemoteStop");
  let viewerPeer=null,conn=null,currentCall=null,hostMode="screen",isQuarter=false,isStopped=false,retryTimer=null;
  function setStatus(text){statusEl.textContent=text;}
  function connectToHost(){if(isStopped)return;viewerPeer=new Peer(undefined,PEER_CONFIG);viewerPeer.on("open",attemptDataConnection);viewerPeer.on("call",call=>{currentCall=call;call.answer();call.on("stream",remoteStream=>{videoEl.srcObject=remoteStream;videoEl.play().catch(()=>{});setStatus(hostMode==="screen"?"Live • තිරය (Screen)":"Live • කැමරාව (Camera)");});call.on("close",()=>{if(!isStopped)setStatus("සම්බන්ධතාවය බිඳ වැටුණි");});});viewerPeer.on("error",err=>{if(isStopped)return;if(err.type==="peer-unavailable"){setStatus("Host සම්බන්ධ වන තෙක් රැඳී සිටී...");clearTimeout(retryTimer);retryTimer=setTimeout(attemptDataConnection,2500);}else setStatus("දෝෂයකි: "+err.type);});}
  function attemptDataConnection(){if(isStopped||!viewerPeer||viewerPeer.destroyed)return;if(conn&&conn.open)return;conn=viewerPeer.connect(roomId,{reliable:true});conn.on("open",()=>setStatus("සම්බන්ධ විය • වීඩියෝව ලැබෙමින්..."));conn.on("data",data=>{if(data&&data.type==="STATUS"){hostMode=data.mode||hostMode;if(data.error)showToast(data.error);setStatus(hostMode==="screen"?"Live • තිරය (Screen)":`Live • කැමරාව (${data.facing==="user"?"Front":"Back"})`);}});conn.on("close",()=>{if(!isStopped)setStatus("සම්බන්ධතාවය නැවතී ඇත");});}
  function sendCmd(cmd){if(conn&&conn.open)conn.send(cmd);else showToast("තවම Host සමඟ සම්බන්ධ වී නැත");}
  btnToggleMode.addEventListener("click",()=>sendCmd(hostMode==="screen"?"SWITCH_TO_CAMERA":"SWITCH_TO_SCREEN"));
  btnFlipCam.addEventListener("click",()=>sendCmd("FLIP_CAMERA"));
  btnToggleSize.addEventListener("click",()=>{isQuarter=!isQuarter;videoBox.classList.toggle("quarter",isQuarter);});
  btnRemoteStop.addEventListener("click",()=>{isStopped=true;clearTimeout(retryTimer);sendCmd("REMOTE_STOP");setStatus("නවත්වන ලදී (Session Ended)");setTimeout(()=>{if(currentCall){try{currentCall.close();}catch(e){}}if(conn){try{conn.close();}catch(e){}}if(viewerPeer){try{viewerPeer.destroy();}catch(e){}}videoEl.srcObject=null;},300);});
  connectToHost();
}
