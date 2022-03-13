# Index 
1. [Basic Information of the game](#Basic-Information-of-the-game)
   - [Game Description](#Game-Description)
   - [Game References](#Game-References)
2. [Audio Pillars](#Audio-Pillars)
3. [Music and SFX style](#Music-and-SFX-style)
   - [Music](#Music)
   - [SFX](#SFX)
4. [Technology](#Technology)

# Basic Information of the game

## Game Description

The Last Purifier is an action-RPG rogue lite game, set in a mysterious and obscure space, where souls reside after death. This purgatory has an aura of deep darkness surrounding it, and creatures that live within are cursed in different ways. There’s no color around, and the sound of nature is long gone, if ever existed. Distant screams are the only thing that disrupt the eternal silence, followed by the constant sounds of whispers and dragging chains carried by the howling wind. For more information about the game check the [Game Design Document](https://github.com/Project2CITM/The-last-purifier/wiki/Game-Design-Document)

## Game References

Here are our main audio references from other commercial games:

* Darkest Dungeons
* Carrion
* Limbo
* Curse of the Dead Gods
* Dark Souls

# Audio Pillars

<p align=justify>
To describe our main Audio Pillars, we'll be using a short phrase followed by a descriptive paragraph. This is meant to be a guideline for every sound propose during development. Every audio inside the game should evoke one of these pillars, or all of them, to be considered adequate.
</p>

### **Ominous Presence**
<p align=justify>
The corridors are dark and unknown dangers can arrive from any corner. Cursed souls and creatures lurk you, and the only notice you have of them is the constant feeling of eyes looking at you. 
</p>

### **No escape from hell**
<p align=justify>
You will find wandering souls as yourself during your journey, but not all of them will be as sane as you, nor as friendly. Madness and despair are the main emotions you perceive from those around you.
</p>

### **Violence**
Hell is full of violence. The sounds of fighting are the usual, and you can’t escape them, even when you are on the safest of havens.

# Music and SFX style

## [Music](https://github.com/Project2CITM/The-last-purifier/tree/main/Game/Assets/Audio/Music)

### Style
<p align=justify>
Our music style will reflect the three main Audio Pillars, Ominous Presence, No escape from hell and Violence. Depending on the soundtrack, we will pursue a more intriguing or violent style of music. We’re looking for the feeling of tension and unsettling, and so should the music reflect.
Music will be the main focus on audio only on boss fights, where there is no ambience sound.
</p>

### Instrumentation
Our main to-go instrumentation will be wind and string instruments, such as violins or flutes. We’ll be also using drums for the percussion. 

### Recording
<p align=justify>
All music will be created using digital tools or will be acquired through free copyrighted soundtracks. We have no intention of recording real instruments for the time being.
</p>

### Dynamic range
<p align=justify>
In order to reflect our main Audio Pillars, we’ll apply different volumes on our music depending on the current scenario the player is in. When we are on exploration, without any sort of combat, music volume will fade with the ambience SFX. Once we get in combat with normal enemies, volume will rise the necessary amount to create an ambience of action. Finally, when fighting a boss, music will be the main component of the sound experience, looking to embrace the moment of challenge at it’s fullest.
</p>

## [SFX](https://github.com/Project2CITM/The-last-purifier/tree/main/Game/Assets/Audio/SFX)

### Ambience
<p align=justify>
Most scenes on the game will be placed on hostile, dark and ominous ambient. The background sound on these main areas will be of howling wind carrying a variety of unsettling sounds, such as whispers and wails.
</p>
<p align=justify>
On the Hub, where our player is the safest, background sounds are still hostile and have a feeling of danger, but are accompanied by the sound of a small civilization, even if this is just a mere walking on the streets, or the sound of coughs of passing-by strangers or the giggles of a probably madden soul.
</p>

### Sound Palette

These are the main SFXs that used in the game. To check all audio effects, click [here](https://github.com/Project2CITM/The-last-purifier/tree/main/Game/Assets/Audio)


**[Player](https://github.com/Project2CITM/The-last-purifier/tree/main/Game/Assets/Audio/SFX/Player)**

* Attack sound.
* Dodging/rolling
* Hit sound
* Spells (different sound effects for different spells)
* Walking sound
* Picking Up spell
	
**[NPCs](https://github.com/Project2CITM/The-last-purifier/tree/main/Game/Assets/Audio/SFX/NPCs)**

* Dialogue sound.
* Small SFX of humming, coughing, laughing, etc…
* SFX for shops, specially buying items.

**[Enemies](https://github.com/Project2CITM/The-last-purifier/tree/main/Game/Assets/Audio/SFX/Enemies)**

* Attack sound
* Continuous sound that identifies that enemy
* Hit sound

These are the main SFXs every enemy will have. Special enemies, such as a boss or mini-boss, will have additional SFXs for special abilities.

**[UI](https://github.com/Project2CITM/The-last-purifier/tree/main/Game/Assets/Audio/SFX/UI)**

* Hover over option
* Select/Click on option

### Dynamic Range
SFX will be on different layers, depending on its importance and functionality. There will be 3 layers to sort SFX on importance. 

Layer 1 will be for background and ambience sounds. It will have a low volume to prevent the player from mishearing any other important sounds. -28 / -20 dB

Layer 2 will be for any sound non-gameplay related that needs to be heard above the ambience, such as NPCs SFX, or walking sounds. -20 / -12 db

Layer 3 will be for every Gameplay Related SFX, such as attacks, hits and so on. -12/ -6 dB

# Technology
We will be using Audacity and DaVinci Resolve for editing and composing our audio files.

### Platforms
Our goal is to release the game only on Windows PC. 

### Audio file format
The file format we’ll be using is .ogg for music files and .wav for SFX. Ambience sounds will be interpreted as music depending on their length.

### Data Budget
For the time being, we will not limit our data budget for audio files because file size will be most likely not an issue with such a small project.

### Naming conventions
* Music files: mus_musicName.ogg
* SFX files: sfx_sfxName.wav
* Ambience files: amb_ambienceName.ogg









