# Text2Image comparison

Comparing different TextToImage generators across a range of properties and capabilities.


### Models tested
- [Latent Diffusion](https://replicate.com/nicholascelestin/latent-diffusion) from Replicate
- MidJourney
- [Latent Majesty Diffusion LMD1.6](https://colab.research.google.com/github/multimodalart/MajestyDiffusion/blob/main/latent.ipynb#scrollTo=fmafGmcyT1mZ)


- Prompts - see [prompts.txt](prompts.txt)

## Concepts

How well does the bot create images to capture abstract concepts?

> _The definition of beauty_

| bot        | image                                                                                                                                  |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| midjourney | [<img width='250px' src="beauty/mj1.png" />](beauty/midj.png) <img width='250px' src="beauty/mj2.png" />                                                                        |
| simulacra  | <img width='250px' src="beauty/simu.png" /> <img width='250px' src="beauty/simu2.png" /> <img width='250px' src="beauty/simu3.png" />  |
| ldif       | <img width='250px' src="beauty/ldif1.png" /> <img width='250px' src="beauty/ldif2.png" /> <img width='250px' src="beauty/ldif3.png" /> |

# Faces

> A high resolution photo of a girl putting make up on in the mirror looking at herself

| bot        | image                                            | comment |
| ---------- | ------------------------------------------------ | ------- |
| midjourney | <img width='250px' src="mirror-girl/mj1.png" /> <img width='250px' src="mirror-girl/mj2.png" /> <img width='250px' src="mirror-girl/mj3.png" /> |
| simulacra  | <img width='250px' src="mirror-girl/simu.png" /> |

> A color paparazzi photo of Mick Jagger eating a hamburger national inquirer cover

| bot        | image                                          | comment |
| ---------- | ---------------------------------------------- | ------- |
| midjourney | <img width='250px' src="paparazzi/mj1.png" /> <img width='250px' src="paparazzi/mj2.png" /> |
| simulacra  | <img width='250px' src="paparazzi/simu.png" /> |

> a realistic beautiful woman, night time, wavy hairstyle, white hair, character concept art, created by Ross Tran, intricate accurate details, artstation trending, octane render, cinematic color grading, muted colors, soft light, cinematic, 8K

| bot        | image                                                                                                                                                |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| midjourney | <img width='250px' src="real-beauty/midj.png" />                                                                                                     |
| simulacra  | <img width='250px' src="real-beauty/simu.png" /> <img width='250px' src="real-beauty/simu2.png" /> <img width='250px' src="real-beauty/simu3.png" /> |

# Scenes

> rainy tokyo street scene at night lots of neon lights reflections high resolution photo

| bot        | image                                                                                                                               |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| midjourney | [<img width='250px' src="tokyo/midj.png" />](tokyo/midj.png)                                                                        |
| simulacra  | [<img width='250px' src="tokyo/simu.png" />](tokyo/simu.png)                                                                        |
| ldif       | <img width='250px' src="tokyo/ldif1.png" /> <img width='250px' src="tokyo/ldif2.png" /> <img width='250px' src="tokyo/ldif3.png" /> |
| min-dalle  | <img width='250px' src="tokyo/min-dalle-iter-8.png" />                                                                              |

> Time travelers

| bot        | image                                                                                                     |
| ---------- | --------------------------------------------------------------------------------------------------------- |
| midjourney | [<img width='250px' src="time-travelers/midj.png" />](time-travelers/midj.png)                            |
| simulacra  | <img width='250px' src="time-travelers/simu.png" />                                                       |
| ldif       | <img width='250px' src="time-travelers/ldif1.png" /> <img width='250px' src="time-travelers/ldif2.png" /> |

> Two ships passing in the night

| bot        | image                                                                                                                              |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| midjourney | [<img width='250px' src="ships/midj.png" />](ships/midj.png)                                                                       |
| simulacra  | <img width='250px' src="ships/simu.png" />                                                                                         |
| ldif       | <img width='250px' src="ships/ldif1.png" /> <img width='250px' src="ships/ldif2.png" /><img width='250px' src="ships/ldif3.png" /> |

> _Unicorns and rainbows for everyone_

| bot        | image                                                                                                       |
| ---------- | ----------------------------------------------------------------------------------------------------------- |
| midjourney | <img width='250px' src="rainbow-unicorn/mj1.png" />  <img width='250px' src="rainbow-unicorn/mj2.png" />                                                          |
| simulacra  | <img width='250px' src="rainbow-unicorn/simu.png" />  <img width='250px' src="rainbow-unicorn/simu2.png" /> |

> establishing shot: the criminal's lair, laid deep in the mountains, shot from above from a helicopter. bats are flying out of the windows. dark and foggy background. dusky sky approaching sunset

| bot        | image                                     |
| ---------- | ----------------------------------------- |
| midjourney | <img width='250px' src="lair/mj1.png" />  <img width='250px' src="lair/mj2.png" />   |
| simulacra  | <img width='250px' src="lair/simu.png" /> |

# Interpolation

Extending concepts to the fantastical

## Madmax Kermit

> a still of Kermit the Frog in Mad Max Fury Road

| bot                                                                                                                            | image                                                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| dalle-2                                                                                                                        | <img width='250px' src="madmax-kermit/dall.jpg" />                                                                                                                                                             |
| simulacra                                                                                                                      | <img width='250px' src="madmax-kermit/simu.png" /> <img width='250px' src="madmax-kermit/simu2.png" /> <img width='250px' src="madmax-kermit/simu3.png" /><img width='250px' src="madmax-kermit/simu4.png" />  |
| midjourney                                                                                                                     | <img width='250px' src="madmax-kermit/midj2.png" /> <img width='250px' src="madmax-kermit/midj3.png" /> <img width='250px' src="madmax-kermit/midj4.png" /> |
| [LMD1.6](https://colab.research.google.com/github/multimodalart/MajestyDiffusion/blob/main/latent.ipynb#scrollTo=fmafGmcyT1mZ) | <img width='250px' src="madmax-kermit/lmdv16.1.png" /> <img width='250px' src="madmax-kermit/lmdv16.2.png" />                                                                                                  |
| [LDiff](https://github.com/CompVis/latent-diffusion)                                                                           | <img width='250px' src="madmax-kermit/ldif1.png" /> <img width='250px' src="madmax-kermit/ldif2.png" />                                                                                                      |

## Madmax Muppets

> Muppets in Mad Max

| bot                                                                                                                            | image                                                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| dalle-2                                                                                                                        | <img width='250px' src="madmax-muppets/dall.jpg" />  <img width='250px' src="madmax-muppets/dall2.jpg" />  <img width='250px' src="madmax-muppets/dall3.jpg" />  <img width='250px' src="madmax-muppets/dall4.jpg" /> |
| simulacra                                                                                                                      | <img width='250px' src="madmax-muppets/simu.png" /> <img width='250px' src="madmax-muppets/simu2.png" /> <img width='250px' src="madmax-muppets/simu3.png" /><img width='250px' src="madmax-muppets/simu4.png" />     |
| midjourney                                                                                                                     | <img width='250px' src="madmax-muppets/midj2.png" /> <img width='250px' src="madmax-muppets/midj3.png" /> <img width='250px' src="madmax-muppets/midj4.png" />    |
| [LMD1.6](https://colab.research.google.com/github/multimodalart/MajestyDiffusion/blob/main/latent.ipynb#scrollTo=fmafGmcyT1mZ) | <img width='250px' src="madmax-muppets/lmdv16.1.png" /> <img width='250px' src="madmax-muppets/lmdv16.2.png" />                                                                                                       |



## Octopus Climber

> A huge octopus climbing up the Empire State building

| bot        | image                                          |
| ---------- | ---------------------------------------------- |
| midjourney | <img width='250px' src="octoclimb/mj1.png" />  <img width='250px' src="octoclimb/mj2.png">  |
| simulacra  | <img width='250px' src="octoclimb/simu.png" /> |

## Octopus Skater

> an octopus riding a skateboard

| bot        | image                                           |
| ---------- | ----------------------------------------------- |
| midjourney | <img width='250px' src="octoskater/mj1.png" /> <img width='250px' src="octoskater/mj2.png"> <img width='250px' src="octoskater/mj3.png"> |
| simulacra  | <img width='250px' src="octoskater/simu.png" /> |
| LMD 1.6    | <img width='250px' src="octoskater/lmd.png" />  |

## Panda Bicycle

> photograph of a panda riding a bicycle

| bot        | image                                                                                                                                                                                                                                               |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| midjourney | <img width='250px' src="panda-bike/mj1.png" /> <img width='250px' src="panda-bike/mj2.png" /> <img width='250px' src="panda-bike/mj3.png" />                                                                                                                                                                        |
| simulacra  | <img width='250px' src="panda-bike/simu.png" /> <img width='250px' src="panda-bike/simu2.png" /> <img width='250px' src="panda-bike/simu3.png" /> <img width='250px' src="panda-bike/simu4.png" /> <img width='250px' src="panda-bike/simu5.png" /> |

image 5 expanded to:
> Painting of a Panda riding a bicycle realistic detailed digital art by Maxwell Boas Jessica Rossier Christian Dimitrov Anton Fadeev trending on Artstation CGSociety rendered in Unreal Engine 4k HQ



> Ghostbusters inside a glass jar, insanely detailed, epic lighting, cinematic composition, hyperrealistic, 8k render

| bot        | image                                                                                                                                                                                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| midjourney | <img width='250px' src="ghostbusters/mj1.png" /> <img width='250px' src="ghostbusters/mj2.png" />                                         |
| simulacra  | <img width='250px' src="ghostbusters/simu.png" /> <img width='250px' src="ghostbusters/simu2.png" /> <img width='250px' src="ghostbusters/simu3.png" /> <img width='250px' src="ghostbusters/simu4.png" /> <img width='250px' src="ghostbusters/simu5.png" /> |

> a new type of fish discovered in the deepest darkest sea, neon lighting vivid saturated palette

| bot        | image                                                                                                                                                                                                                                          |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| midjourney | <img width='250px' src="neon-fish/mj1.png" /> <img width='250px' src="neon-fish/mj2.png" /> <img width='250px' src="neon-fish/mj3.png" />                                                                                                                                                                       |
| simulacra  | <img width='250px' src="neon-fish/simu.png" /> <img width='250px' src="neon-fish/simu2.png" /> <img width='250px' src="neon-fish/simu3.png" /> <img width='250px' src="neon-fish/simu4.png" />  |

# Storytelling

> _For sale baby shoes, never worn_

| bot        | image                                                                                            | ..  |
| ---------- | ------------------------------------------------------------------------------------------------ | --- |
| midjourney | <img width='250px' src="baby-shoes/mj1.png" /> <img width='250px' src="baby-shoes/mj2.png" />                                                | ..  |
| simulacra  | <img width='250px' src="baby-shoes/simu.png" /> <img width='250px' src="baby-shoes/simu2.png" /> | ..  |

> _It was a dark and stormy night_

| bot        | image                                                                                              | ..  |
| ---------- | -------------------------------------------------------------------------------------------------- | --- |
| midjourney | <img width='250px' src="dark-stormy/mj1.png" />  <img width='250px' src="dark-stormy/mj2.png" />                                                   | ..  |
| simulacra  | <img width='250px' src="dark-stormy/simu.png" /> <img width='250px' src="dark-stormy/simu2.png" /> | ..  |

> a paparazzi photograph of Jesus going into a nightclub. Flash photography, blurred people

| bot        | image                                                                                                                                                                                              | ..  |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| midjourney | <img width='250px' src="jesus-club/mj1.png" /> <img width='250px' src="jesus-club/mj2.png" />                                                                                                                                                   | ..  |
| simulacra  | <img width='250px' src="jesus-club/simu.png" /> <img width='250px' src="jesus-club/simu2.png" /> <img width='250px' src="jesus-club/simu3.png" /> <img width='250px' src="jesus-club/simu4.png" /> | ..  |

# Objects

> an invention for keeping everyone happy

| bot        | image                                                                                                  | ..  |
| ---------- | ------------------------------------------------------------------------------------------------------ | --- |
| midjourney | <img width='250px' src="happy-machine/mj1.png" /> <img width='250px' src="happy-machine/mj2.png" /> <img width='250px' src="happy-machine/mj3.png" />                                                      | ..  |
| simulacra  | <img width='250px' src="happy-machine/simu.png" /> <img width='250px' src="happy-machine/simu2.png" /> |

# Emotion

> how a panic attack feels

| bot        | image                                                                                                                                                                                                                                                         | ..  |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| midjourney | <img width='250px' src="panic-attack/mj1.png" /> <img width='250px' src="panic-attack/mj2.png" /> <img width='250px' src="panic-attack/mj3.png" /> <img width='250px' src="panic-attack/mj4.png" />                                                                                                                                                                                                             | ..  |
| simulacra  | <img width='250px' src="panic-attack/simu.png" /> <img width='250px' src="panic-attack/simu2.png" /> <img width='250px' src="panic-attack/simu3.png" /> <img width='250px' src="panic-attack/simu4.png" /> <img width='250px' src="panic-attack/simu5.png" /> | ..  |

## calm, psychedelic

> calm, psychedelic

| bot        | image                                           |
| ---------- | ----------------------------------------------- |
| midjourney | <img width='250px' src="calm-psych/midj.png" /> |
| simulacra  | <img width='250px' src="calm-psych/simu.png" /> |

# Illustrative

> The court jester cyberpunk playing card illustration

| bot        | image                                                                                                | ..  |
| ---------- | ---------------------------------------------------------------------------------------------------- | --- |
| midjourney | <img width='250px' src="cyber-jester/mj1.png" /> <img width='250px' src="cyber-jester/mj2.png" />                                                     | ..  |
| simulacra  | <img width='250px' src="cyber-jester/simu.png" /> <img width='250px' src="cyber-jester/simu2.png" /> |

# Style Transfer

> noah's ark painting by picasso

| bot        | image                                             | ..  |
| ---------- | ------------------------------------------------- | --- |
| midjourney | <img width='250px' src="noah-picasso/mj1.png" /> <img width='250px' src="noah-picasso/mj2.png" /> <img width='250px' src="noah-picasso/mj3.png" />  | ..  |
| simulacra  | <img width='250px' src="noah-picasso/simu.png" /> | ..  |

> noah's ark painting by Jack Kirby

| bot        | image                                                                                                                                                                                              |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| midjourney | <img width='250px' src="noah-kirby/mj1.png" />  <img width='250px' src="noah-kirby/mj2.png" />                                                                                                                                                    |
| simulacra  | <img width='250px' src="noah-kirby/simu.png" /> <img width='250px' src="noah-kirby/simu2.png" /> <img width='250px' src="noah-kirby/simu3.png" /> <img width='250px' src="noah-kirby/simu4.png" /> |

> Cubist Art, create a painting or sculpture that is abstract and geometric in style. The work should be composed of basic shapes and have aflat, two-dimensional appearance. The colors should be bold and primary colors.

| bot        | image                                       |
| ---------- | ------------------------------------------- |
| midjourney | <img width='250px' src="cubist/midj.png" /> |
| simulacra  | <img width='250px' src="cubist/simu.png" /> |

# Complex sentences

Mixing multiple subjects in a sentence can confuse the bot. One item can overpower another eg

- Empire State and Octopus - Empire State is more important than Octopus, perhaps as it has more references (like a TFIDF filter on BoW)
- Octopus and Building - a more fair match

potentially you can also change the focus of the sentence by adding more adjectives or emphasizing the subject?

> Close up photograph of adjective adjective <subject>
vs
> <subject> doing <action> to <object>

This can then be embellished into a full prompt

> Rare photo of horror scene: An octopus sits on the side of a skyscraper, atmosphere of death by dragan bibin hans thoma greg rutkowski Alexandros Pyromallis Nekro chet zar michael hussar, detailed

| bot        | image                                                                                                                                                                                                                                                              | prompt                                                                                                                                                                                               |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| midjourney | <img width='250px' src="complex/octopus-empire-state/midj.png" />                                                                                                                                                                                                  | A huge octopus climbing up the outside of the Empire State building                                                                                                                                  |
| midjourney | <img width='250px' src="complex/octopus-skyscraper/midj.png" />                                                                                                                                                                                                    | Close up photograph of a huge scary Octopus with many tentacles climbing a skyscraper                                                                                                                |
| midjourney | <img width='250px' src="complex/octopus-scene/midj.png" /> <img width='250px' src="complex/octopus-scene/midj2.png" /> <img width='250px' src="complex/octopus-scene/midj3.png" />                                                                                 | Rare photo of horror scene: An octopus sits on the side of a skyscraper, atmosphere of death by dragan bibin hans thoma greg rutkowski Alexandros Pyromallis Nekro chet zar michael hussar, detailed |
| simulacra  | <img width='250px' src="complex/octopus-empire-state/simu.png" /> <img width='250px' src="complex/octopus-empire-state/simu2.png" />                                                                                                                               | A huge octopus climbing up the outside of the Empire State building                                                                                                                                  |
| simulacra  | <img width='250px' src="complex/octopus-skyscraper/simu.png" /> <img width='250px' src="complex/octopus-skyscraper/simu2.png" /> <img width='250px' src="complex/octopus-skyscraper/simu3.png" /> <img width='250px' src="complex/octopus-skyscraper/simu4.png" /> | Close up photograph of a huge scary Octopus with many tentacles climbing a skyscraper                                                                                                                |
| simulacra  | <img width='250px' src="complex/octopus-scene/simu.png" />                                                                                                                                                                                                         | Rare photo of horror scene: An octopus sits on the side of a skyscraper, atmosphere of death by dragan bibin hans thoma greg rutkowski Alexandros Pyromallis Nekro chet zar michael hussar, detailed |

----

<style type="text/css" rel="stylesheet">
h2 {
    border-bottom: 1px solid #ccc;
}
img {
    width: 250px;
    border-radius: 5px;
    /*box-shadow: -1px -1px 2px #CCC;*/
}
</style>
