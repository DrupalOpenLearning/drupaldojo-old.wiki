<p><strong><a href="https://www.twitch.tv/">Twitch.tv</a></strong> provides a free streaming platform to allow anyone to stream sessions completely free of charge.</p>

<p>To use Twitch you need some streaming software I always recommend <strong><a href="https://obsproject.com/">OBS</a></strong>&nbsp;primarily because it is free but also because it is available for all platforms.&nbsp;</p>

<p>Ideally, you will want a dedicated Mic and graphics card also but I have seen some users with a few tweaks create good quality content without an expensive setup.</p>

<p>Go to <strong>Open Broadcaster Software</strong> website <a href="https://obsproject.com/">here</a></p>

<p>Now go to the <strong>Download </strong>page and select the icon for your operating system it will turn blue when selected, now&nbsp;choose an installation method you want to use from the list of versions to download.</p>

![](http://www.danielpickering.co.uk/sites/default/files/inline-images/1_3.png)

<p>The installation will vary depending on your operating system but should be straightforward once you have completed installation you will need to run and configure OBS.</p>

<p>I have used OBS for a few hours now on and off for different things so for easy of configuration I will attach the screen prints of my configuration.&nbsp;</p>

<p>Adding a screen capture:</p>

<p>In the Sources box, you can select what you want to be loaded and place it accordingly in the display. Click on the + symbol&nbsp;</p>

![](http://www.danielpickering.co.uk/sites/default/files/inline-images/2_2.png)

<p>Now you will have a list of options I would personally recommend you capture individual windows rather than the screen as anything happening in the background even though it can not be displayed will still <span>cause&nbsp;</span>lag in your stream.</p>

<p>&nbsp;Select the window you want to capture</p>

![](http://www.danielpickering.co.uk/sites/default/files/inline-images/3_2.png)

<p>Depending on your machine again you will probably want to play with this a little to make sure that it is working correctly.&nbsp;</p>

<p>Now we have set what is to be displayed we need to review our settings and open an account on Twitch.tv if you have not already done so. You should not really have to change much in the settings but for ease of configuration, I will share my configuration details.</p>

<p><strong>Stream Settings:</strong></p>

![](http://www.danielpickering.co.uk/sites/default/files/inline-images/4_2.png)

<p>You will need your stream key but I will come back to that when we look at twitch.tv</p>

<p><strong>Output Settings:</strong></p>

![](http://www.danielpickering.co.uk/sites/default/files/inline-images/5_1.png)

<p><strong>Note:&nbsp;</strong></p>

<p>For bandwidth reasons I have set my stream to <strong>Rescale Output</strong> because it turns out my unlimited internet has a fair usage&nbsp;hourly limit and streaming 1080p at 60 frames, I exceeded my bandwidth in under 2 hours. Rescaling to 1280x720 reduced my stream down to 720p which put me under the hourly usage so with these settings I can stream for as long as I like. This is <strong>Virgin Media</strong> I am referring to. If you should decide that you would like to stream professionally you might want to avoid them.&nbsp;</p>

<p><strong>Bitrate </strong>is also a setting you can change depending on your setup and quality of internet generally speaking 2500 is a happy medium for many.</p>

<p><strong>Video Settings:</strong></p>

![](http://www.danielpickering.co.uk/sites/default/files/inline-images/6_0.png)

<p>As you can see on the base settings I am recording at 1920x1080 but it is being rescaled to 1280x720 at 30FPS.</p>

<p>You should not need to tweak any other settings.</p>

<p>Now in Twitch.Tv we need to find our key to stream.</p>

<p><strong>Twitch.TV Settings:</strong></p>

<p>Sign in and go to&nbsp;https://www.twitch.tv/settings/channel about half way down this page we will find an option to <strong>archive the stream</strong> we want to enable this option.&nbsp;</p>

![](http://www.danielpickering.co.uk/sites/default/files/inline-images/7_0.png)


<p>Now under security&nbsp;https://www.twitch.tv/settings/security make sure you have the stream set so that others can export your video.</p>

![](http://www.danielpickering.co.uk/sites/default/files/inline-images/8_0.png)


<p>We will need this if we are to add it to our collection of videos.</p>

<p>Now we need to add our key to OBS go to&nbsp;https://www.twitch.tv/<strong>yourusername</strong>/dashboard/settings from here select <strong>Stream Key&nbsp;</strong></p>

![](http://www.danielpickering.co.uk/sites/default/files/inline-images/9_0.png)

<p>Copy the key into OBS as we showed earlier on the <strong>stream settings</strong></p>

<p>Finally, test the stream is working.</p>

<p>Open <strong>OBS </strong>press <strong>Start Streaming </strong>&amp; <strong>Start Recording</strong>&nbsp;this way you have a backup should something happen to your connection.</p>

<p>Wait for a second and make sure both have changed from start to stop and you should see a live preview like this:</p>

![](http://www.danielpickering.co.uk/sites/default/files/inline-images/10_1.png)

<p>If possible you should leave the chat window open so that people can talk to you while you stream. If you have limited screen space it would be worth while going through the OBS plugins to find a text overlay or have chat open on a Tablet / Phone</p>

<p>For more information on Twitch, I recommend you read Suz Hinton post on a year of streaming with Twitch which you can read <a href="https://medium.freecodecamp.org/lessons-from-my-first-year-of-live-coding-on-twitch-41a32e2f41c1">here</a></p>
