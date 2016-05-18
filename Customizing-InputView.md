## InputView customization

The InputView classes that MonkeyKit provides can be customized via XML. The following attributes are available:
- `attachmentDrawable`

Sets the drawable for the attachment button found at the left of `AttachmentInputView` and `MediaInputView`. The default size of the drawable is 50dp. The default drawable is: 

![Default attachment button drawable](https://github.com/Criptext/MonkeyUIAndroid/blob/master/monkeykitui/src/main/res/drawable-mdpi/ic_action_attachment.png)


- `sendTextDrawable`

Sets the drawable for the send button found at the right of all Input Views. The default size of the drawable is 50dp. The default drawable is:

![Default text button drawable](https://github.com/Criptext/MonkeyUIAndroid/blob/master/monkeykitui/src/main/res/drawable-mdpi/ic_action_send_now.png)


- `sendAudioDrawable`

Sets the drawable for the send audio button found at the right of `AudioInputView` and `MediaInputView`. The default size of the drawable is 50dp. The default drawable is:

![Default audio button drawable](https://github.com/Criptext/MonkeyUIAndroid/blob/master/monkeykitui/src/main/res/drawable-mdpi/btn_mic.png)

- `editTextDrawable`

Sets the drawable for the background of the `EditText` found in all Input Views. 

- `backgroundDrawable` 

Sets a drawable for the background of the Input View. The background of the Input View does not necessarily take all the space of the Input View. By default the height is capped at 50dp and the rest of the background is transparent. The Input View may actually be bigger because some of the views it contains may require additional space when they are used. The default background is a solid white color. 

- `useDefaultCamera`

If set to true, adds an option to the attachment menu that when clicked uses the camera to take a new photo and send it to the chat. It is true by default, you can set it to false to hide this option.

- `useDefaultGallery`

If set to true, adds an option to the attachment menu that when clicked opens the device's photo gallery to select a photo and send it to the chat. It is true by default, you can set it to false to hide this option.