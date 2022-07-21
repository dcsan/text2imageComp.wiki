# Storytelling

## v1 The fairy and the Ogre

The basic prompt and story.

| image                                                                  | prompt                                                                 |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| <img width='250px' src="storytelling/fairytale/v1/simu/p1/simu.png" /> | once upon a time a fairy girl got lost in the forest                   |
| <img width='250px' src="storytelling/fairytale/v1/simu/p2/simu.png" /> | a fairy girl bumped into a hideous ogre                                |
| <img width='250px' src="storytelling/fairytale/v1/simu/p3/simu.png" /> | the ogre was very kind to the fairy girl                               |
| <img width='250px' src="storytelling/fairytale/v1/simu/p4/simu.png" /> | the ogre and the fairy girl became very good friends                   |
| <img width='250px' src="storytelling/fairytale/v1/simu/p5/simu.png" /> | the fairy girl learned from the ogre that appearances can be deceiving |


## v2 (Studio Ghibli style) with Simulacra

By expanding the prompts and applying more detail for each character throughout, we can get a more common style across the whole story.


Checking continuity of images






| image                                                                   | prompt                                                                                                                          |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| <img width='250px' src="storytelling/fairytale/v2/simu/p1/simu3.png" /> | studio ghibli a pretty young girl in a red hood is lost in the forest late at night darkness scary                              |
| <img width='250px' src="storytelling/fairytale/v2/simu/p2/simu5.png" /> | studio ghibli a pretty young girl in a red hood meets a green ogre in the dark forest. the ogre is holding a candle and smiling |
| <img width='250px' src="storytelling/fairytale/v2/simu/p3/simu.png" />  | studio ghibli the huge green ogre is smiling and offers to help a scared and pretty girl in a dark forest                       |
| <img width='250px' src="storytelling/fairytale/v2/simu/p4/simu.png" />  | studio ghibli A small and pretty girl is kissing the huge green ogre and she is smiling in the forest                           |
| <img width='250px' src="storytelling/fairytale/v2/simu/p5/simu.png" />  | the fairy girl learned from the ogre that appearances can be deceiving                                                          |

## v2 (Studio Ghibli style) with MidJourney

Same prompts

| image                                                                  | prompt                                                                                                                          |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| <img width='250px' src="storytelling/fairytale/v2/midj/p1/midj.png" /> | studio ghibli a pretty young girl in a red hood is lost in the forest late at night darkness scary                              |
| <img width='250px' src="storytelling/fairytale/v2/midj/p2/midj.png" /> | studio ghibli a pretty young girl in a red hood meets a green ogre in the dark forest. the ogre is holding a candle and smiling |
| <img width='250px' src="storytelling/fairytale/v2/midj/p3/midj.png" /> | studio ghibli the huge green ogre is smiling and offers to help a scared and pretty girl in a dark forest                       |
| <img width='250px' src="storytelling/fairytale/v2/midj/p4/midj.png" /> | studio ghibli A small and pretty girl is kissing the huge green ogre and she is smiling in the forest                           |
| <img width='250px' src="storytelling/fairytale/v2/midj/p5/midj.png" /> | the fairy girl learned from the ogre that appearances can be deceiving                                                          |




## Reusable Components / Expanded text

To separate and "name" characters so they can be reused in other scenes, with consistency. Like some type of definition.

```yaml
defs:
    - girl: A pretty girl wearing a red cape
    - forest: A dark and scary looking forest with many tall green trees.
    - ogre: A huge green, ugly Ogre with a nice smile.
    - fireplace: A warm fireplace glowing red and yellow.
    - style: In the style of Studio Ghibli, blurred background
```

To set common modifiers to be appended to the prompts until further notice, to apply consistency to the scenes.

So a basic prompt:

> Once upon a time
> <span class='word'>a girl</span>
> got lost in
> <span class='word'>the forest</span>

gets transformed to:

> Once upon a time
> <span class='block'>A small and pretty girl wearing a red cape</span>
> got lost in
>
> <span class='block'>A dark forest with many tall green trees.</span>
> <span class='block'>In the style of Studio Ghibli, blurred background</span>


prompts:

| before                            | after                                                                                                                                                                                                        |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A girl is lost in the forest      | A pretty girl wearing a red cape / is lost in / A dark and scary looking forest with many tall green trees in the style of Studio Ghibli                                                                     |
| The girl met a scary looking Ogre | A pretty girl wearing a red cape / met / A huge green, ugly Ogre with a nice smile / who is holding a candle / in / A dark and scary looking forest with many tall green trees in the style of Studio Ghibli |



----

<style type="text/css" rel="stylesheet">
img {
    width: 250px;
    border-radius: 10px;
}
h2 {
    border-top: 1px solid #ccc;
    margin-top: 30px;
}
blockquote {
    font-style: italic;
}
.word {
    color: #00cccc;
    border: 1px solid #00cccc;
    /* background-color: #00cccc; */
    padding: 1px 3px 1px 3px;
    border-radius: 5px;
}
.block {
    color: #00cccc;
    border: 1px solid #00cccc;
    /* background-color: #006666; */
    padding: 1px 3px 1px 3px;
    border-radius: 5px;
}
</style>
