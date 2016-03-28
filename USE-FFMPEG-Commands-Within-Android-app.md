For applying filter at frame level you can take help of 

`RecorderThread.setFilters`

But for functionality like adding Watermark after video recording is finished: 

1. You can **add your own ffmpeg.so file** -> Currently it is : ../jniLibs/armeabi-v7a/ffmpeginvoke.so
2. **Add java file to declare JNI native method call** -> Currently it is : co.vine.android.recorder.FFmpegInvoke

Now just call native method !
Currently : com.sourab.videorecorder.util.Processor

In CustomUtil.java : 
You can find its call sample like:
 ```
public static void addBitmapOverlayOnVideo(Context context, String videoPath, String bitmapPath, String outputPath, int width, int height) {
        (new Processor(getEncodingLibraryPath(context), context)).newCommand().enableOverwrite().addInputPath(videoPath).setWaterMark(bitmapPath).setThread().setPreset().setStrict().processToOutput(outputPath);
  }
```
Now if you want to apply any new ffmpeg command 
Usually there will be input path of video and output path of video.

3. Simply **create a method with your own ffmpeg commands**  : here done in CustomUtil.java

`(new Processor(getEncodingLibraryPath(context), context)).newCommand().enableOverwrite().addInputPath(videoPath)`

and inbetween your commands 
`.setWaterMark(bitmapPath).setThread().setPreset().setStrict()`

and ending with 
`.processToOutput(outputPath)`

To create your command, simply create a method in Processor.java like 

``public Processor setWaterMark(String imagePath) {``
        ``this.mCommand.add("-vf");``
        ``this.mCommand.add("movie=" + imagePath + "  [watermark]; [in][watermark] overlay=main_w-overlay_w-10:10 [out]");``
        ``return this;``
    ``}``

