Quick AJAX request, then set a error message to show and hide the controls, etc.

`// Check if file exists`
	`$(document).ready(function() {`
		`$.ajax({`
			`url: video.src,`
			`type: 'HEAD',`
			`error: function() {`
				`video.src = 'error.mp4';`
				`video.autoplay = true;`
				`video.loop = true;`
				`controls.style.display = 'none';`
				`info.style.display = 'none';`
				`bigplay.style.visibility = 'hidden';`
				`error.style.display = '';`
			`},`
`success: function() {`
`// File Exists`
`}`
`});`
`});`