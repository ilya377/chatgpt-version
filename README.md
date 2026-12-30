# Crosshair HP (Fabric, Minecraft 1.21.11)

## Build the jar
On your PC: install JDK 21 and Gradle 9.2+, open a terminal in this folder, run `gradle build`.
The mod is `build/libs/crosshair-hp-1.0.0.jar`.

Without installing anything: upload this folder's contents (including `.github`) to a new GitHub
repository, open the Actions tab, wait for the build, then download `crosshair-hp-jar`.

## Install
Install Fabric Loader for 1.21.11, then put the mod jar and Fabric API (1.21.11) in your `mods` folder.

## Config
`config/crosshairhp.json` is created on first launch. Edit it, then type `/hphud reload` in game.

| Option | Default | Meaning |
|---|---|---|
| enabled | true | Turn the number on or off |
| offsetX / offsetY | 0 / 16 | Position relative to the crosshair |
| scale | 1.0 | Text size |
| textShadow | true | Drop shadow |
| showOutOf20 | true | `17/20` or just `17` |
| showHalfHp | true | Show values like `20.5` |
| onlyFirstPerson | true | Hide in third person |
| redBelow | 10.0 | Red under this HP |
| yellowFrom | 20.5 | Yellow from this HP while you have golden hearts |
| normalColor / lowColor / goldenColor | white / red / yellow | Hex colors |
