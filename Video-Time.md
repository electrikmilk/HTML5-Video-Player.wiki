#Current Duration

This was a hard one, I'll admit that.

Getting the player seekbar to know the time in the video is easy

`<input type="range" id="seekbar" value="0">`

video.duration and video.currentTime output single digit numbers, so for the range, this works. The hard part was getting the current time and duration in **minutes** and **seconds**.

`	// Duration`
	`(function() {`
		`var onDurationChange = function() {`
			`if (video.readyState) {`
				`var minutes = parseInt(video.duration / 60, 10);`
				`var seconds = Math.round(video.duration % 60);`
				`if (seconds.toString().length == 1) {`
					`var seconds = "0" + seconds;`
				`}`

				`document.getElementById("duration").innerHTML = minutes + ":" + seconds;`
			`}`
		`};`

		`video.addEventListener('durationchange', onDurationChange);`
		`onDurationChange();`
	`})();`

	`// Current Time`
	`(function() {`
		`var onTimeChange = function() {`
			`if (video.readyState) {`
				`var minutes = parseInt(video.currentTime / 60, 10);`
				`var seconds = Math.round(video.currentTime % 60);`
				`if (seconds.toString().length == 1) {`
					`var seconds = "0" + seconds;`
				`}`

				`document.getElementById("current").innerHTML = minutes + ":" + seconds;`
			`}`
		`};`

		`video.addEventListener('timeupdate', onTimeChange);`
		`onTimeChange();`
	`})();`


So we actually have to parse these numbers and round them up to get minutes and seconds. Seriously, they don't tell you this stuff in average tutorials about video controls. Not to praise myself, but to say that this is ridiculous that people are too lazy to just tell people this or at least provide a reference script somewhere. Every player that meets all the needs like telling the current time, etc. is some paid widget like JW Player.


Then we add an event listener so when the user changes the position of the seekbar it seeks through the video.

`// Event listener for the seek bar`
	`seekBar.addEventListener("change", function() {`
		`// Calculate the new time`
		`var time = video.duration * (seekBar.value / 100);`
		`// Update the video time`
		`video.currentTime = time;`
	`});`