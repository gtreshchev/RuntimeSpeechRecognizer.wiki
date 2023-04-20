![Runtime Speech Recognizer Documentation](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/banner.jpg)

Runtime Speech Recognizer is an open-source plugin that enables real-time, offline speech recognition. Based on [Whisper OpenAI technology](https://github.com/openai/whisper), particularly [whisper.cpp](https://github.com/ggerganov/whisper.cpp) library, and supports multiple language models pre-selected in the plugin's settings.

Please be aware that the 4.27 engine may experience more errors in speech recognition, particularly in streaming mode, and speech recognition may also take longer. We're currently investigating this issue.

## How to install
There're two ways to install the plugin:
1. [Through the marketplace](https://www.unrealengine.com/marketplace/product/2b33311abdb048819664a6cfe0bbd90d).
2. Manual installation. Select and download [the release](https://github.com/gtreshchev/RuntimeSpeechRecognizer/releases) for the required engine version, extract the archive into your plugins project folder to get the following path: **"[ProjectName] / Plugins / RuntimeSpeechRecognizer"**. Then download the language models by following [this page](https://github.com/gtreshchev/RuntimeSpeechRecognizer/wiki/2.-How-to-use-language-models) if needed.


## Basic description
This plugin provides real-time speech recognition using advanced algorithms based on [whisper.cpp](https://github.com/ggerganov/whisper.cpp) library. It matches incoming audio data, provided as a stream or non-stream input, against pre-trained language models.

## Troubleshooting
Sometimes it's necessary to manually add the language model located in `Content/RuntimeSpeechRecognizer` in your project folder to `Additional Asset Directories To Cook` (which is `DirectoriesToAlwaysCook` in C++). The added path should be `Game/RuntimeSpeechRecognizer`. P.S. This issue will be resolved to handle automatically at some point.