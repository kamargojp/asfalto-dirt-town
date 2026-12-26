# Asphalt mod for Dirt Town | Mod do asfalto

Needed by the **Asphalt Plant** and the **Spreader ES 14** on the Steam Workshop. Made for Dirt Town 0.2.0.

## English

1. **[Download asfalto_dirt_town.zip](https://github.com/kamargojp/asfalto-dirt-town/releases/latest/download/asfalto_dirt_town.zip)** and extract the whole zip.
2. Close Dirt Town.
3. Run `INSTALL.bat`, press Enter and wait for **DONE**.
4. Subscribe to the machines on the Steam Workshop and start the game.

**What the installer does:** downloads [Dirt Town Mod Loader 4.1.4](https://github.com/veilednet/DirtTownModLoader) from its official page if it is missing (and checks the file), copies the asphalt mod, and turns on "extended luau".

**Good to know**
- "Extended luau" lets any mod change the terrain. Only join rooms with people you trust.
- Everyone in the room needs this same asphalt mod.
- Concrete also gets the colour of asphalt, because rolled asphalt becomes concrete in the game.
- Multiplayer has not been fully tested yet.
- To remove it, close the game and run `REMOVE.bat`. It also turns "extended luau" off.

**Manual install (without the .bat)**
1. Close the game and open its folder (Steam: right click Dirt Town > Manage > Browse local files).
2. Download `DirtTownModLoader_4.1.4.zip` from the [official page](https://github.com/veilednet/DirtTownModLoader/releases/tag/v4.1.4) and copy `version.dll` next to `dirttown.exe`.
3. Copy `arquivos/asfalto_macio` from our zip into the `mods` folder of the game (create it if missing).
4. Start the game once, up to the menu, and close it.
5. In `mod_configs/mod_loader.ini`, change `extended luau = false` to `extended luau = true`.

**Antivirus warning?** The installer uses PowerShell to download the Mod Loader, and some antivirus programs may distrust that. The code is in [`arquivos/instalar.ps1`](arquivos/instalar.ps1). The Mod Loader is an unsigned file by another author and may also be flagged. Do not turn your antivirus off.

## Português

Necessário para a **Usina de Asfalto** e o **Espalhador ES 14** da Oficina da Steam. Feito para o Dirt Town 0.2.0.

1. **[Baixe o asfalto_dirt_town.zip](https://github.com/kamargojp/asfalto-dirt-town/releases/latest/download/asfalto_dirt_town.zip)** e extraia o zip inteiro.
2. Feche o Dirt Town.
3. Clique em `INSTALL.bat`, aperte Enter e espere aparecer **PRONTO**.
4. Se inscreva nas máquinas na Oficina da Steam e abra o jogo.

**O que o instalador faz:** baixa o [Dirt Town Mod Loader 4.1.4](https://github.com/veilednet/DirtTownModLoader) da página oficial, se faltar (e confere o arquivo), copia o mod do asfalto e liga o "extended luau".

**Bom saber**
- O "extended luau" deixa qualquer mod mexer no terreno. Entre só em sala de gente de confiança.
- Todos na sala precisam deste mesmo mod do asfalto.
- O concreto também fica com cor de asfalto, porque o asfalto rolado vira concreto no jogo.
- Ainda não foi bem testado com duas pessoas.
- Para tirar, feche o jogo e clique em `REMOVE.bat`. Ele também desliga o "extended luau".

**Instalação manual (sem o .bat)**
1. Feche o jogo e abra a pasta dele (Steam: botão direito em Dirt Town > Gerenciar > Ver arquivos locais).
2. Baixe o `DirtTownModLoader_4.1.4.zip` na [página oficial](https://github.com/veilednet/DirtTownModLoader/releases/tag/v4.1.4) e copie o `version.dll` para o lado do `dirttown.exe`.
3. Copie `arquivos/asfalto_macio` do nosso zip para a pasta `mods` do jogo (crie se não existir).
4. Abra o jogo uma vez até o menu e feche.
5. Em `mod_configs/mod_loader.ini`, troque `extended luau = false` por `extended luau = true`.

**O antivírus reclamou?** O instalador usa o PowerShell para baixar o Mod Loader, e alguns antivírus podem desconfiar disso. O código está em [`arquivos/instalar.ps1`](arquivos/instalar.ps1). O Mod Loader é um arquivo sem assinatura, de outro autor, e também pode dar alerta. Não desligue o seu antivírus.
