<p align="center"><img src="ZenSalon/banner.jpg" alt="Zen Salon. Mix pieces from all your mods. Make outfits fit your own body." width="100%"></p>

A plugin for FINAL FANTASY XIV with [XIVLauncher and Dalamud](https://goatcorp.github.io/).

It looks through the mods in your Penumbra folder and finds everything in them that can be worn by itself: glasses, bags, belts, hats, tails, jewellery, weapons and tattoos. You mix the pieces as you like, with any outfit and in your own colours. It also makes outfits fit you that were made for another body.

**Newest version: 0.21.2** (2 January 2027). Outfits fit far better now and do not crumple any more, gloves and shoes can be changed one by one, and a right click takes the fit off again. [Everything that is new](CHANGELOG.md)

[Get it](#get-it) · [First steps](#first-steps) · [What it can do](#what-it-can-do) · [What your friends see](#what-your-friends-see) · [Questions and answers](#questions-and-answers) · [Good to know](#good-to-know) · [If something is wrong](#if-something-is-wrong)

> **This is a test version.** It works, but it has not been on many computers yet.

## Get it

| You need | What for |
|---|---|
| **Penumbra** | It holds your mods |
| **Glamourer** | It puts the pieces on you |
| A body mod | Only for tattoos and for **Upscale outfit** |

1. In the game, type `/xlsettings` and open the tab **Experimental**.
2. Go down to **Custom Plugin Repositories** (not "Dev Plugin Locations"), paste this link into the empty line, press **+** and then save:

   ```
   https://raw.githubusercontent.com/Zen-Cyan/Zen-Salon/main/repo.json
   ```

3. Type `/xlplugins`, search for **Zen Salon** and press **Install**.

New versions show up in the same list, with an **Update** button.

## First steps

1. Type `/zsalon`.
2. Press **Set it up**. This makes a small mod called "Zen Salon" in your Penumbra folder. Only the small files of what you wear lie in it. There is nothing to pick in it, just leave it there.
3. Open **Your mods**. The first search takes a few seconds, more if you have a great many mods.
4. Choose a shelf at the top, **Head** or **Waist** for example, and click a picture.
5. Press **Put it on**. The small cross on a picture takes just that one off again.

**Preview** at the top right opens a second window that shows your character with everything you have clicked and not put on yet. Only you can see it. Turn it with the left mouse button, move it with the right one, and go nearer with the wheel.

**What is what**, at the bottom of the list on the left, explains every small sign.

## What it can do

### Pieces out of your mods

<img src="ZenSalon/mods.png" alt="Ten pieces for the chest, out of different mods" width="720">

- There are twelve shelves, from **Face** to **Tails**, and a search over all of them.
- Nothing is imported, and no mod is changed. The part you want is cut out at the moment you wear it. So keep the mod, but it does not have to be switched on.
- Something is missing? Tick **Doubtful ones too**, or press **Pick by hand**, open the mod and take any part of it.
- A right click on a picture shows what its mod has to choose from: another shape, another sign, another light. What you pick there counts for the salon alone.

### Your own colours, and rings on any finger

<table>
<tr>
<td width="50%"><img src="ZenSalon/colours.png" alt="Another colour for a bag"></td>
<td width="50%"><img src="ZenSalon/fingers.png" alt="The same ring on two fingers"></td>
</tr>
<tr>
<td>A right click on a picture shows the colours the piece is made of. Click one and pick another. Only your piece gets it.</td>
<td>A right click on a ring shows your ten fingers. Tick the ones you want it on, several at once are fine.</td>
</tr>
</table>

### Make it fit

A piece that was made for another body cuts into yours, or floats over it. Right click, **Make it fit**: it is laid on you as you are, with everything Customize+ does to you. Straps bend, buckles keep their shape, and it moves with your skin.

**Adjust a piece** under the preview opens a small workshop with long bars. Move, turn and size the piece by hand, as a whole or in one direction only. It follows at once, and you can undo every step.

### Upscale outfit

<img src="ZenSalon/outfit.png" alt="The page Upscale outfit: what you wear on top, all outfits of your mods below" width="720">

You like an outfit, but it was never made for your body?

1. Put it on, or click it in the list and press **Wear it**.
2. Press **Fit to me**. The plugin finds out for which body it was made and moves all of it over to yours. That takes a few seconds, and you see it in the preview first.
3. The same button puts it on you.

If you want it different, **Adjust your outfit** under the preview has bars for that:

| Bars | What they do |
|---|---|
| **Upper body** | Looser or tighter at your chest, back, waist and arms |
| **Lower body** | Looser or tighter at your hips, bottom, thighs and calves |
| **Brush** | Push single places out, pull them in or smooth them, right in the picture |
| **By itself** | How far it stays away from your skin, and how much a wide skirt or a coat goes along with your shape |

- **One by one:** the five things you wear stand on top: head, top, gloves, bottom and shoes. A small cross takes just that one off, and a click brings it back.
- **No clicks at all:** with the tick **Fit whatever I put on, by itself** everything you put on out of a mod is made to fit, no matter how you put it on.
- **Glamourer:** a fitted outfit stays fitted, also in an outfit you have saved there. One tick switches all your fitted versions off and on again.
- **You liked the original better?** A right click has **Unfit**, and it is again as its maker has made it. The mods themselves are never changed.

It needs two things: a body mod on you, and the mod of the body the outfit was made for somewhere in your Penumbra folder. That one does not have to be switched on, and another size of the same body will do.

### Weapons

<img src="ZenSalon/weapons.png" alt="The page Weapons: all kinds of weapons, and where they can hang" width="720">

Wear any weapon of the game or of your mods as a piece: on the back, at the hip, on the thigh or in a hand, single or as a pair. The bars under the preview take it up to three metres to every side, turn it all the way round, and make it larger, longer or thicker.

It is for the look only. Your skills still use the real one, and you choose whether that can be seen.

### Tattoos

<img src="ZenSalon/tattoos.png" alt="The page Tattoos: whole arms, from one mod" width="720">

The tattoos of your mods, taken off their skins and put on yours, one by one. Move and turn them, make them smaller or larger, give them another colour, or put them somewhere else altogether. Your own skin stays as it is, with everything you already have on it.

### My looks

<img src="ZenSalon/looks.png" alt="Five saved looks" width="720">

**Save as a look** at the bottom of every page keeps everything the salon has put on you, with its colours and its fit. One click on the page **My looks** brings it back. Your clothes are not part of it.

Nothing gets lost in between, either. What you have clicked and not put on yet is still there when you open another page, and after a restart.

### Group pose

What you wear comes along. With the tick **It stays open in Gpose** in the settings you can go on in there: what you change goes straight onto your posing character, and a piece follows while you hold a bar.

### Settings

- **Space on your disk** shows how much room the plugin takes, with buttons to clear it.
- **Live** shows what it needs of your PC at the moment: time in every frame, memory, and what is written to the disk.
- **Lighter for friends** is explained right below.

## What your friends see

Friends see all of it if you share your looks with a sync plugin, like any other mod. They don't need Zen Salon for that.

A hat out of an outfit uses only a corner of that outfit's pictures, but whoever sees it would have to load all of them. **Lighter for friends** puts just that corner into small pictures of their own, only for what you wear. It looks the same.

| What you wear | What a friend loads, once |
|---|---|
| A piece out of a mod | About 4 MB instead of 22 (the average in a folder with 750 mods) |
| A piece of a fitted outfit | About 4 MB more |
| Tattoos | 6 to 11 MB for your skin, all of them together |

## Questions and answers

<details>
<summary><b>Does it change my mods?</b></summary>

No. It only reads them. The only thing it writes into your Penumbra folder is its own small mod "Zen Salon". **Wear it** on the page **Upscale outfit** switches a mod on for the moment only, and nothing of that is written into your collection.

</details>

<details>
<summary><b>I put something on, but I can't see it.</b></summary>

1. Did you press **Put it on**? Until then only the preview shows it, and the picture has a pink dot.
2. Look at the row on top: **Earrings**, **Necklace**, **Bracelets** and the two rings. Everything you wear hangs on one of these, and the dot has to be green. **All on** puts all five on you.
3. They go off when you change your outfit or your job? Tick **Keep them on**.

</details>

<details>
<summary><b>An outfit comes out wrong after "Fit to me".</b></summary>

Most likely the body it was made for is not in your Penumbra folder, and the plugin took the one that comes nearest. Many makers name it on their page. Put that body mod into Penumbra (you don't have to switch it on) and press **Search again**.

The body is there, but the plugin took another one? Press **Adjust your outfit** under the preview, pick the piece, and choose the right body at **Made for**.

Still wrong? Then please tell me the name of the outfit and of your body. That helps more than anything else.

</details>

<details>
<summary><b>Which bodies does it know?</b></summary>

It reads the bodies out of your own Penumbra folder, so there is no fixed list. It was tried with 108 outfits of many makers, made for many different bodies. All of them were laid on one body so far, so other bodies have been tested much less. Men's bodies have not been tried at all.

</details>

<details>
<summary><b>Can it fit the game's own clothes?</b></summary>

No, only clothes out of mods.

</details>

<details>
<summary><b>Can I delete a mod when I wear something out of it?</b></summary>

Better not. The piece and its colours still come out of it. Switching it off is fine.

</details>

<details>
<summary><b>Does it slow the game down?</b></summary>

**Settings**, **Live** shows you what it costs on your PC. Fitting something and painting a tattoo run beside the game. When you put something on, there is one short redraw.

</details>

<details>
<summary><b>Does it send anything to the internet?</b></summary>

No. The plugin has no connection of its own. What your friends see goes through your sync plugin.

</details>

<details>
<summary><b>How do I get rid of it?</b></summary>

Press **Clear everything** in its settings, remove **Zen Salon** in `/xlplugins`, and delete the mod "Zen Salon" in Penumbra. All your other mods are as they were.

</details>

## Good to know

- Everything hangs on five pieces of jewellery, the "First Light" set. Glamourer puts them on you, so you need not own them. While the plugin is on, they can't be seen themselves. One of them can hold ten materials. If it is full, the salon says so.
- What swings on an outfit hangs still here. A hat does not hide your hair. Light and sparks of a weapon do not come along, and a tattoo that glows on the skin it comes from does not glow here.
- **Make it fit** is still new. Wide skirts and capes are hard for it. On Roegadyn and Hrothgar men, what sits on shoulders and upper arms can come out too large.
- **Upscale outfit** is newer still. Hands in gloves, feet in shoes and arms that are modelled in a pose stay as they were made. A top that was made for a much smaller chest can look stretched right under yours.
- Tattoos come from skins that were made for the same kind of body as yours.
- The preview rests in duties, in cutscenes and in group pose.
- It is for everybody: all peoples of the game, women and men. What was made for another people is brought into the shape of yours, the way the game does it.
- Mods and plugins are not supported by the makers of the game. Use them at your own risk.

## If something is wrong

After an update of the game it may need a new version.

**Settings**, **Copy the report** has everything that helps to repair it: versions, the text of the error, what was noted last, and what was found in group pose. Your character's name is taken out of it. Read it before you post it anywhere, names of mods and folders can be in it. Then [open an issue here](https://github.com/Zen-Cyan/Zen-Salon/issues).

---

<sub>Zen Salon is a fan project. It is not made, checked or supported by Square Enix. FINAL FANTASY XIV © SQUARE ENIX. Penumbra, Glamourer and Customize+ are made by other people, and it could do nothing without them. Thank you!</sub>
