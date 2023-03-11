## Important information
If you have downloaded the plugin from sources, you should download all language model files manually and place them in the **"Plugins / RuntimeSpeechRecognizer / Content"** directory ([here](https://github.com/gtreshchev/RuntimeSpeechRecognizer/tree/main/Content), where the README.md file is located). Currently, they can be found at the following locations:

https://huggingface.co/datasets/ggerganov/whisper.cpp

https://ggml.ggerganov.com

An alternative option is to download the plugin with pre-installed language models. You can find the latest versions of the plugin with included language models [here](https://drive.google.com/drive/folders/1cyM9EQI4f-Qt4tnEwGUW9ah5AuUD1cXP?usp=share_link).

## Selecting and packaging models

To select and package a specific language model with your project, go to the plugin's settings in the Editor and choose the desired model size and language (either multilingual or English-only). The Editor will then generate a language model asset, located at **"Content / RuntimeSpeechRecognizer / LanguageModel.uasset"** in your project, which will be packaged with your project. If you no longer need the plugin, you can delete this asset manually.

![](https://github.com/gtreshchev/RuntimeSpeechRecognizer/raw/main/Resources/Documentation/plugin_settings.jpg)

Only the selected model will be packaged with your project, so there is no need to worry about the others as they will be cut off during the packaging phase.

## Available models

This is a table of supported language models and their properties. From the list of current pre-trained ggml models, only the `large-v1` model is not supported.

| Model     | Disk   | Mem     |
| ---       | ---    | ---     |
| tiny      |  75 MB | ~390 MB |
| tiny.en   |  75 MB | ~390 MB |
| base      | 142 MB | ~500 MB |
| base.en   | 142 MB | ~500 MB |
| small     | 466 MB | ~1.0 GB |
| small.en  | 466 MB | ~1.0 GB |
| medium    | 1.5 GB | ~2.6 GB |
| medium.en | 1.5 GB | ~2.6 GB |
| large     | 2.9 GB | ~4.7 GB |