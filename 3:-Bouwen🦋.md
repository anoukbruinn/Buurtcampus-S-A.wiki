Nadat wij het design hebben gemaakt zijn we begonnen met het aanmaken van branches. Wij hebben verschillende branches aangemaakt en hebben aan de hand van pull requests deze gemerged. 

***

Wij hadden verschillende taken uitgedeeld. Suus ging namelijk over de header: Suus legt hieronder uit hoe ze te werk is gegaan en nog een voorbeeld van de code die ze heeft gebruikt.

TIjdens het bouwen heb ik mij voornamelijk gefocust op de header en het menu. Ik wilde het menu graag zonder javascript maken en puur met css, voor de progressive enhancement. Dit heb ik gedaan door een checkbox te gebruiken om ook te zorgen dat de toegankelijkheid goed is. Ik heb onderschat hoeveel tijd hierin ging en ben er uiteindelijk te lang mee bezig geweest. Wel ben ik blij met het eindresultaat en heb ik er veel van geleerd. Tijdens het bouwen was het ook nog even wennen aan de branches, dat je voor alles het beste een nieuwe branche kan maken zodat de code up to date blijft. Aan het einde van de sprint had ik hem helemaal door en ging dat heel makkelijk.

'' html 
  <a href="/"><img src="assets/Logo-plantswap.png" alt="logo plantswapt"></a>

          <input type="checkbox" id="nav-checkbox" class="nav-checkbox" tabindex="0">

          <label for="nav-checkbox" class="nav-toggle"></label>

          <ul class="nav-menu" role="menubar" aria-haspopup="true">

            <li><a href="/" role="menuitem" aria-label="Home">Home</a></li>

            <li><a href="/what-the-plant" role="menuitem" aria-label="Link what the plant">What the plant</a></li>

            <li><a href="#" role="menuitem" aria-label="Blije smiley">:)</a></li>

            <li><a href="/toevoegen" role="menuitem" aria-label="Toevoegen">Toevoegen</a></li>

          </ul>

        </nav> 
''