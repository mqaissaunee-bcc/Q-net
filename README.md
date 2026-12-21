# Q Net

A browser-based network simulator for learning TCP/IP. No install, no server.

## Publish on GitHub Pages

Upload everything in this folder to the root of a repository and turn on Pages:

- `index.html` is the simulator.
- `lessons/` holds the lesson pages (labNN for networking, secNN for security), an index, a command reference, and a Q Net to Cisco IOS cheat sheet.

The "Open the lesson" button in each lab links to `lessons/labNN.html`, so keep the folder name.

## Useful links

- `index.html?lab=5` opens straight into Lab 5. Security labs 1 to 6 are `?lab=21` to `?lab=26`.
- `index.html?exam=1` hides hints, step results and "Why did it fail?".
- `index.html?pack=my-lab.qnetlab.json` loads a lab pack stored next to index.html.

## Writing your own lab

Help, then "Open the lab author". Build the starting network, add steps, save the lab pack.
Students load a pack with Open file or through a `?pack=` link.
