#Current Time and Video Duration

This was a hard one, I'll admit that.

Getting the player seekbar to know the time in the video is easy

`<input type="range" id="seekbar" value="0">`

`video.duration` and `video.currentTime` output single digit numbers, so for the range, this works. The hard part was getting the current time and duration in **minutes** and **seconds**.

`var minutes = parseInt(video.duration / 60, 10);`

`var seconds = Math.round(video.duration % 60);`

`if (seconds.toString().length == 1) {`

`var seconds = "0" + seconds;`

`}`

`document.getElementById("duration").innerHTML = minutes + ":" + seconds;`

Then on duration change the video will automatically call this function.

`video.addEventListener('durationchange', onDurationChange);`
`onDurationChange();`
`})();`

So we actually have to parse these numbers and round them up to get minutes and seconds. Seriously, they don't tell you this stuff in average tutorials about video controls. Not to praise myself, but to say that this is ridiculous that people are too lazy to just tell people this or at least provide a reference script somewhere. Every player that meets this need (telling the current time, etc.) is some paid widget like JW Player.