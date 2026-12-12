# Fetch!

A seek-and-find game with works from the National Gallery of Art: each round shows a work with a dog
somewhere in it; click the dog before the clock runs out. 1,749 works, in Easy, Medium and Hard.

One static page (`index.html`) with the game data built in; images load from NGA's IIIF image service.
The dogs were found by image-recognition scans of the NGA open data and each was confirmed by a person
(see the companion timeline, Dogs in NGA Art).

Experimental prototype. Things may change or break. This experiment is not affiliated with or endorsed
by the National Gallery of Art.

## Deploy

No build step. On Vercel: Add New → Project → import this repo, framework preset "Other", deploy.
On Netlify: Add new site → Import from Git → this repo, no build command, publish directory `.`.
