Creating sources, or an input source, if you would like to see it that way, is relatively simple using the Web Audio API. 

You may have several ways to change the way your application searches and streams your audio file to the processing chain. 

A simple way to do this is to set an HTML5 audio tag as the source:
` var myAudio = document.getElementById("audio-source");
  var myAudiosource = audioCtx.createMediaElementSource(myAudio);`

Another way is to perform the search in an ajax request to a specific address, 
`var soundSource;

  ajaxRequest = new XMLHttpRequest();

  ajaxRequest.open('GET', 'https://mdn.github.io/voice-change-o-matic/audio/concert-crowd.ogg', true);

  ajaxRequest.responseType = 'arraybuffer';


  ajaxRequest.onload = function() {
    var audioData = ajaxRequest.response;

    audioCtx.decodeAudioData(audioData, function(buffer) {
      soundSource = audioCtx.createBufferSource();
      convolver.buffer = buffer;
    }, function(e){ console.log("Error with decoding audio data" + e.err);});

    //soundSource.connect(audioCtx.destination);
    //soundSource.loop = true;
    //soundSource.start();
  };

  ajaxRequest.send();`


