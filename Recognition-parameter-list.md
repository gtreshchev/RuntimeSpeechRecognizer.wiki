These parameters can only be set while the recognizer is not running.

This is not an exhaustive list of parameters available in Whisper. Only the most important ones are exposed here. If necessary, this list will be updated.

## Set Recognition Parameters
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_recognition_parameters.jpg)

Sets the parameters for speech recognition. If you want to change only specific parameters, consider using the individual setter functions.



## Set Streaming Defaults
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_streaming_defaults.jpg)

Sets the default parameters suitable for streaming speech recognition.



## Set Non Streaming Defaults
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_nonstreaming_defaults.jpg)

Sets the default parameters suitable for non-streaming speech recognition.



## Set Num Of Threads
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_num_of_threads.jpg)

Sets the number of threads to use for speech recognition. Set this value to 0 to use the number of cores.



## Set Language
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_language.jpg)

Sets the language to use for speech recognition. Must be supported by the selected language model in the Editor settings.

Setting the language to Auto will decrease the recognition accuracy and performance.



## Set Translate To English
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_translate_to_english.jpg)

Sets whether to translate the recognized words to English. If true, the language model must be multilingual.



## Set Step Size
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_step_size.jpg)

Sets the step size in milliseconds. Determines how often to send audio data for recognition. 5000 ms (5 seconds) is used by default.


## Set No Context
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_no_context.jpg)

Sets whether to use past transcription (if any) as initial prompt for the decoder.



## Set Single Segment
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_single_segment.jpg)

Sets whether to force single segment output (useful for streaming).



## Set Max Tokens
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_max_tokens.jpg)

Sets the maximum number of tokens (words) per text segment (0 = no limit).



## Set Speed Up
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_speed_up.jpg)

Sets whether to speed up the recognition by 2x using Phase Vocoder.



## Set Audio Context Size
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_audio_context_size.jpg)

Sets the size of the audio context.



## Set Temperature To Increase
![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/set_temperature_to_increase.jpg)

Sets the temperature to increase when falling back when the decoding fails to meet either of the thresholds below.