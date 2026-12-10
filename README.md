Welcome to my professional page! This page contains high-level details of my past professional work, code snippets of my personal projects, and some info about me and how I like to spend my down time. You can also find my LinkedIn profile [here](https://www.linkedin.com/in/jacob-leisey-bartsch/) and my Github repositories, including the one powering this site, [here](https://github.com/jacob-leisey-bartsch). 

<!-- <p align="center">
	<img src="/headshot.png" width="200" height="200" />
</p> -->

# Navigation
* [Home](https://jacob-leisey-bartsch.github.io)
* [Professional Work](https://jacob-leisey-bartsch.github.io/pages/professional-work)
* [Personal Projects](https://jacob-leisey-bartsch.github.io/pages/personal-projects)
* [Down Time](https://jacob-leisey-bartsch.github.io/pages/down-time)


<script>
	async function getData(){
	   res = await fetch('https://api.chess.com/pub/player/j_snake/stats');
	   data = await res.json();
	   console.log(data.chess_bullet.last.rating);
	}
	getData();
</script>