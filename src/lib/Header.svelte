<script lang="ts">
    import { resolve } from '$app/paths';
</script>

<div class = "homebutton">
    <a href={resolve('/')}><img src="https://solfitzgerald.github.io/Portfolio/Images/icons8-home-48.png" alt = "Home" style="width:42px;height:42px;"></a>
</div>

<div class = "toprow">
    <h1>Sol FitzGerald - Composer</h1>

</div>


<center>
    <h2 style:margin-left=-5%;><a href="{resolve('/Games')}">Games</a></h2>

    <h2 style:margin-left=5%;><a href="{resolve('/Documentary')}">Documentary</a></h2>

    <h2 style:margin-left=5%;><a href="{resolve('/AnimationFilm')}">Animation/Film</a></h2>

    <h2 style:margin-left=5%;><a href="{resolve('/PersonalMusic')}">Personal Music</a></h2>

</center>

<style>
    h1 {text-align: center; font-family:verdana;}
	h2 {
        display: inline-block; /* Allows width, height, and vertical margins */
        padding: 0px 4px;
	}

    .toprow {
        display: flex;
        gap: 0px;           /* Adds space between the two items */
        align-items: center; /* Vertically aligns them if one is taller */
        text-align: center;
        justify-content: center;
        }

    .homebutton {
        display: flex;
        position: fixed;
        gap: 0px;           /* Adds space between the two items */
        align-items: center; /* Vertically aligns them if one is taller */
        text-align: center;
        justify-content: center;
        }

</style>