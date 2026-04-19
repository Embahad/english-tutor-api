# english-tutor-api
AI English speaking tutor backend
Diff: chat.tsx
artifacts/english-tutor/src/pages/chat.tsx
-3
+15
    const SpeechRecognition =
      window.SpeechRecognition || (window as unknown as { webkitSpeechRecognition: typeof window.SpeechRecognition }).webkitSpeechRecognition;
    if (!SpeechRecognition) {
      alert("Speech recognition not supported in this browser");
      return;
    }
    const recognition = new SpeechRecognition();
    recognition.lang = "en-US";
    recognition.interimResults = false;
    recognition.onstart = () => setIsListening(true);
    recognition.onend = () => setIsListening(false);
    recognition.onerror = () => setIsListening(false);
    recognition.onresult = (event) => {
      const voiceText = event.results[0][0].transcript;
      setInput(voiceText);
      const text = event.results[0][0].transcript;
      console.log("Heard:", text);
      setInput(text);
    };
    recognition.onerror = (event) => {
      console.log("Mic error:", event.error);
      alert("Microphone error: " + event.error);
      setIsListening(false);
    };
    recognitionRef.current = recognition;
