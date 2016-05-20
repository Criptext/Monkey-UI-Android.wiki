MonkeyKit UI supports creating and viewing voice notes and photos. For this, you need more than a UI library. You need classes that can manipulate different media file types. We decided to include such classes so that you can quickly have a functioning chat. Some of these classes are very basic and don't implement the functionalities for every need. However , you can extend this classes to implement your own functionalities without having to completely change how the UI Kit works.

## Playing voice notes

A voice note message can be played by pressing the play button in the `MonkeyHolder`. For the user to actually be able to listen to it, you must set an `AudioPlaybackHandler` object to `MonkeyAdapter`. This class is basically a `MediaPlayer` with high level methods to interact with `MonkeyAdapter`. `MonkeyAdapter` will call this class when the user wants to start or pause playback. `AudioPlaybackHandler` also calls `MonkeyAdapter` to update the `SeekBar` periodically in the voice note's UI during playback. These are the public methods:

- `initPlayer` 

Initializes the media player. It should be called on the `onStart()` callback of your activity.
- `initPlayerWithFrontSpeaker`

Initializes the media player with audio stream type `STREAM_VOICE_CALL`, so that it uses the front speaker, which is the one used for voice calls.
- `onPauseButtonClicked` 

`MonkeyAdapter` calls this method when the user presses the pause button. It pauses playback.
- `onPlayButtonClicked` 

`MonkeyAdapter` calls this method when the user presses the play button. It starts/resumes playback.
- `onProgressManuallyChanged`

`MonkeyAdapter` calls this method when the user touches the `Seekbar` to change the playback position. It changes playback accordingly.
- `pauseAudioHolderPlayer`

Pauses media playback. this is useful to pause playback in other events not only when the user presses the pause button. For example, you might want to pause playback when your activity is stopped. 
- `releasePlayer`

Releases the media player. This should be used for cleanup in the activity's `onStop()` callback.

If you want to implement your own way of playing audio files, you can subclass `AudioPlaybackHandler` and override these methods to follow your desired behavior so that, you don't break `MonkeyAdapter` in the process.

## Recording voice notes

A voice note can be recording by holding down the record button in `AudioInputView`. The class that actually records the user's voice and saves it into an audio file must extend the abstract class `VoiceNoteRecorder`. `AudioInputView` calls methods from `VoiceNoteRecorder` when the user wants to record a new voice note. The methods that you need to implement in your custom `VoiceNoteRecorder` are:

- `startRecording` called when the user starts the recording.
- `stopRecording` called when the user successfully finishes the recording.
- `cancelRecording` callled when the user cancells the recording.

By default `AudioInputView` uses its own implementation, `DefaultVoiceRecorder`. You can use a different one using the function `setVoiceNoteRecorder()`.

