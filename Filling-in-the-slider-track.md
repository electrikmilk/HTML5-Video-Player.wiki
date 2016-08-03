Credit for this goes to this guy: http://codepen.io/jonomcleish/pen/rDIsJ

`	//Slider track`

	`$(function() {`

		`$('.wrap').addClass('loaded');`

		`video.addEventListener("timeupdate", function() {`
			`var val = $('#seekbar').val();`
			`var buf = ((100 - val) / 4) + parseInt(val);`
			`$('#seekbar').css(`
				`'background',`
				`'linear-gradient(to right, #3498db 0%, #3498db ' + val + '%, rgba(255,255,255,.5) ' + val + '%, rgba(255,255,255,.5) ' + buf + '%)'`
			`);`
		`});`

		`volumeBar.addEventListener("change", function() {`
			`var val = $('#volumebar').val();`
			`var buf = parseInt(val * 100);`
			`$('#volumebar').css(`
				`'background',`
				`'linear-gradient(to right, #3498db 0%, #3498db ' + buf + '%, rgba(255,255,255,.5) ' + buf + '%, rgba(255,255,255,.5) ' + buf + '%)'`
			`);`
		`});`

		`muteButton.addEventListener("click", function() {`
			`var val = $('#volumebar').val();`
			`var buf = parseInt(val * 100);`
			`$('#volumebar').css(`
				`'background',`
				`'linear-gradient(to right, #3498db 0%, #3498db ' + buf + '%, rgba(255,255,255,.5) ' + buf + '%, rgba(255,255,255,.5) ' + buf + '%)'`
			`);`
		`});`

		`var timeout;`
		`$('.wrap').bind('focusin mouseover mousedown hover', function() {`
			`window.clearTimeout(timeout);`
			`$(this).addClass('hover');`
		`});`
		`$('.wrap').bind('focusout mouseout mouseup', function() {`
			`window.clearTimeout(timeout);`
			`timeout = setTimeout(function() {`
				`removeHoverClass();`
			`}, 1000);`
		`});`

		`function removeHoverClass() {`
			`if (!$('.wrap').is(":hover")) {`
				`$('.wrap').removeClass('hover');`
			`}`
		`}`

	`});`

plus some CSS

`#seekbar {`
	`-webkit-appearance: none;`
	`background: linear-gradient(to right, #3498db 0%, #3498db 0%, rgba(255, 255, 255, .5) 0%, rgba(255, 255, 255, .5) 62.5%);`
	`cursor: pointer;`
	`height: 4px;`
	`margin: 0;`
	`transitionx: 0.1s ease-in;`
	`vertical-align: bottom;`
	`width: 100%;`
	`margin-top: 2.8px;`
`}`

`input[type=range]::-webkit-slider-thumb {`
	`-webkit-appearance: none;`
	`background: #aeaeae;`
	`border-radius: 8px;`
	`box-shadow: inset 0 0 0 5px #eaeaea;`
	`height: 0;`
	`transitionx: 0.1s ease-in;`
	`width: 0;`
`}`

`.wrap:hover input[type=range]::-webkit-slider-thumb,`
`.wrap.hover input[type=range]::-webkit-slider-thumb {`
	`width: 16px;`
	`height: 16px;`
`}`

`.loaded input[type=range],`
`.loaded input[type=range]::-webkit-slider-thumb {`
	`transition: 0.1s ease-in;`
`}`

`.wrap:hover input[type=range],`
`.wrap.hover input[type=range] {`
	`height: 8px;`
`}`

`input[type=range]::-moz-slider-thumb {`
	`-webkit-appearance: none;`
	`background: #aeaeae;`
	`border-radius: 8px;`
	`box-shadow: inset 0 0 0 5px #eaeaea;`
	`height: 0;`
	`transitionx: 0.1s ease-in;`
	`width: 0;`
`}`

`.wrap:hover input[type=range]::-moz-slider-thumb,`
`.wrap.hover input[type=range]::-moz-slider-thumb {`
	`width: 16px;`
	`height: 16px;`
`}`

`.loaded input[type=range],`
`.loaded input[type=range]::-moz-slider-thumb {`
	`transition: 0.1s ease-in;`
`}`

`#volumebar {`
	`-webkit-appearance: none;`
	`background: linear-gradient(to right, #3498db 100%, #3498db 100%, rgba(255, 255, 255, .5) 0%, rgba(255, 255, 255, .5) 62.5%);`
	`cursor: pointer;`
	`height: 4px;`
	`margin: 0;`
	`transitionx: 0.1s ease-in;`
	`vertical-align: bottom;`
	`width: 100%;`
	`margin-top: 2.8px;`
`}`

`:focus {`
	`outline: none;`
`}`