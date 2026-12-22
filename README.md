# TypeChirp quiet model

A speech recognition encoder adapted to whispers and very soft speech, in Core ML format for Apple silicon. The TypeChirp dictation app downloads it when Quiet Mode is turned on, checks every file against a known SHA-256, and then runs it entirely on the device.

The files are attached to the [release](../../releases). They replace the audio encoder of Whisper large-v3-turbo. The decoder, the mel spectrogram and the tokenizer are the unchanged originals and are not repeated here.

## What it is

- **Based on** OpenAI's [Whisper large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo), used with [Argmax's Core ML conversion](https://huggingface.co/argmaxinc/whisperkit-coreml) of the remaining parts.
- **Changed:** the encoder was fine-tuned so that whispered speech, close or at a distance and with background noise, gives the same result as the same words spoken normally. Its weights were then compressed to a 6-bit palette.
- **English only.** It is a test version. It can still miss or invent words, so check what it writes.

## Training data

Only public recordings under open licences. They were cut, mixed with noise and room sound, and partly turned into imitation whispers. None of them is included here.

| Data | Licence |
| --- | --- |
| [LibriSpeech](https://www.openslr.org/12) (Panayotov, Chen, Povey, Khudanpur) | CC BY 4.0 |
| wSPIRE (SPIRE Lab, Indian Institute of Science) | CC BY 4.0 |
| [Whispered-Sentences](https://huggingface.co/datasets/Hebrish/Whispered-Sentences) (Hebrish) | CC BY 4.0 |
| [MUSAN](https://www.openslr.org/17) (Snyder, Chen, Povey) | CC BY 4.0 |
| [Room impulse responses, OpenSLR 28](https://www.openslr.org/28) (Ko and others) | Apache 2.0 |

## Licence

The original Whisper code and weights are © OpenAI and were published under the MIT and Apache 2.0 licences. No licence has been chosen yet for the changes made here. The files are public so that the app can download them.
