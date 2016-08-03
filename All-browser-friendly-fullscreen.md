`// Event listener for the full-screen button`
	`fullScreenButton.addEventListener("click", function() {`
		`if (video.requestFullscreen) {`
			`video.requestFullscreen();`
		`}`
		`else if (video.mozRequestFullScreen) {`
			`video.mozRequestFullScreen(); // Firefox`
		`}`
		`else if (video.webkitRequestFullscreen) {`
			`video.webkitRequestFullscreen(); // Chrome and Safari`
		`}`
	`});`