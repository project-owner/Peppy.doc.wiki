The Voice Assistant Configuration page can be used to manage voice models. It allows to download new model and swicth between models.

The Voice Assistant can work only if the model is selected.

The models are displayed according to the current language. The list of models will be loaded from the [Vosk web site](https://alphacephei.com/vosk/models). All downloaded models will be saved to the folder **/home/pi/vosk-models**. Each model is a folder with subfolders and files.

Please check the model size before downloading. Large models need more time for downloading. It's not necessary that a large model will provide better voice recognition. Actually I was able to achieve the best results with a small model.

<p align="center">
[[https://github.com/project-owner/Peppy.doc/blob/master/images/software/system-voice-assistant.png|alt=va-config]]
</p>

* **Type** - There is only one assistant type at the moment **Voice Assistant**.
* **Translate Names** - This property allows to translate disc and file names to English.
* **Vosk Models** - The list of Vosk Models. The models can be downloaded (folder /home/pi/vosk/models) and deleted.

[<<Previous](https://github.com/project-owner/Peppy.doc/wiki/Log-File) | [Next>>](https://github.com/project-owner/Peppy.doc/wiki/Audio-Device)

