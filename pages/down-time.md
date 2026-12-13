<link href="./style.css" type="text/css" rel="stylesheet">

# Down Time

# Navigation
* [Home](https://jacob-leisey-bartsch.github.io)
* [Professional Work](https://jacob-leisey-bartsch.github.io/pages/professional-work)
* [Personal Projects](https://jacob-leisey-bartsch.github.io/pages/personal-projects)
* [Down Time](https://jacob-leisey-bartsch.github.io/pages/down-time)


## Chess
While I first learned to play chess when I was 4 years old, I only truly became enamored with the game during the covid-19 lockdown. Since then, I have frequently played matches online at chess.com. My preferred time controls are 1-0 (1 minute allotted to each player with no additional time granted after making a move) and 3-0 (3 minute allotted to each player with no additional time granted after making a move).

<div class="chess-stats" style="text-align: center">
	<div class="chess-stats-box jlb-dark-section" style="padding-bottom: 20px; margin-top: 10px; margin-bottom: 10px;">
		<h3 style="margin-top: 10px;">Current 1-0 Elo</h3>
		<h4 id="current_elo_1" style="margin-top: 10px;"></h4>
	</div>
	<div class="chess-stats-box jlb-dark-section" style="padding-bottom: 20px; margin-top: 10px; margin-bottom: 10px;">
		<h3 style="margin-top: 10px;">Current 3-0 Elo</h3>
		<h4 id="current_elo_3" style="margin-top: 10px;"></h4>
	</div>
</div>

## Volleyball
I have been an avid volleyball player for about 20 years. In addition to playing multiple times a week, I travel and compete in several national tournaments each year. I also volunteer as a board member for a local volleyball league with 300+ players.

![](/vball/00_vball.jpg)
![](/vball/01_vball.JPG)
![](/vball/02_vball.JPG)
![](/vball/03_vball.JPG)
![](/vball/04_vball.JPG)

## Traveling
I absolutely love exploring and experiencing different cities and countries! Here are some favorite sites from my more recent excursions:

![Porto](/travel/porto.jpg)
*Porto: Luís I Bridge*

![Prague](/travel/prague.JPG)
*Prague: Church of Our Lady before Týn Christmas Market*

![Vienna](/travel/rathaus.JPG)
*Vienna: Rathausplatz Christmas Market*
 

 <script>
	async function getData(){
	   res = await fetch('https://api.chess.com/pub/player/j_snake/stats');
	   data = await res.json();
	   return [data.chess_bullet.last.rating, data.chess_blitz.last.rating];
	}
	getData().then((value) => {
		document.getElementById('current_elo_1').innerHTML = value[0];
		document.getElementById('current_elo_3').innerHTML = value[1];
	});
</script>