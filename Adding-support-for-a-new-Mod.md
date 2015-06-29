Crafting Guide represents all its data in the form of simple configuration files and images.  Anyone with a text editor can easily create everything needed to add a new mod.  Here's a guide to how create everything from scratch.

## 1. Fork the repo

Create a fork of this repo in which to make your changes.  If you're not sure how to do this, check out GitHub's [help page](https://help.github.com/articles/fork-a-repo/) to get started.  This will guide you through the process starting from the GitHub website all the way through having the code on your own computer.  You'll need both the [crafting-guide](http://github.com/andrewminer/crafting-guide) and [crafting-guide-data](http://github.com/andrewminer/crafting-guide-data) repos.  They should both be cloned into the same directory.

## 2. Set up your environment

Crafting Guide comes with a number of different command-line scripts for processing data and testing.  You'll need to get your machine set up with a few command-line tools to run them before you can begin.  Start by downloading [Node.js](http://nodejs.org/download/) for your OS and installing it.  Next, open a terminal and navigate to your new local repo.  Run the following commands to get the rest of the tools you need and build everything locally.
```bash
cd ../crafting-guide-data
grunt test
cd ../crafting-guide
sudo npm install -g coffee-script
sudo npm install -g grunt-cli
npm install
grunt clean build
./scripts/server
cd ../crafting-guide-data
```

_**NOTE:** If you're using Windows (instead of MacOS or Linux), you'll want to perform all of these commands using the [Git for Windows](https://msysgit.github.io/) shell.  You will also need to install [rsync](https://www.itefix.net/content/get-cwrsync) manually.  Finally, windows users should leave out the word `sudo` from all commands._

At this point, you'll have a local server running the CraftingGuide website at [http://localhost:8000]
(http://localhost:8000).  As you work with your mod, you should verify your work on your local website.  Your working directory will be in the CraftingGuideData repository: all the remaining commands deal with that repository.

## 3. Create a new directory

Open up your clone of the Crafting Guide Data repository, and create a new directory: `./static/data/<mod_slug>/` where the `mod_slug` is the slug generated from the Mod's official name (see: [About Slugs](https://github.com/andrewminer/crafting-guide/wiki/About-Slugs)).

## 4. Set up Minecraft

The easiest way to access all the raw information is through the game itself.  Start by installing both the mod you want to add and [NotEnoughItems](http://chickenbones.net/Pages/links.html) (along with its dependency, CodeChickenCore).  Then, launch Minecraft, and create a new world for yourself.

## 5. Export the images

When you pop open your inventory, you'll see the NotEnoughItems (NEI) interface.  Click on "NEI Subsets", then "Mod", and finally, hold Shift and click the mod you want to work with.  This will restrict the NEI display to only the items from that mod.

Next, you'll want to drill through the Options, Tools, and Data Dumps buttons.  Mid-way down, you'll see an "Item Panel" row.  Click the "CSV" button until it reads "PNG", and click the button to its left until it reads "48x48". Finally, click the "Dump" button.

Now, if you check your world's directory, you should see a `dumps/itempanel_icons` directory containing all the images for that mod's items.  These will need to be renamed by converting each file name into the slug version.

Next, run the `./scripts/convert-nei-dump <path to .../dumps> <mod> <version>` command to convert the images into the format needed by Crafting Guide.  This will also give you a starter data file for that mod version.

## 6. Create the data files

Create the mod's overall data file by following the [Mod Data Format](https://github.com/andrewminer/crafting-guide/wiki/Mod-Data-Format) guide to create the `./static/data/<mod>/mod.cg` file.

Next is the hard part.  From the last step, you should have a `mod-version.cg` in your Mod's current version directory.  Now, for each item whose image you exported, follow the [Mod Version Data Format](https://github.com/andrewminer/crafting-guide/wiki/Mod-Version-Data-Format) reference to enter all the groups, items, recipes, and other information needed to describe your mod.

Be sure to test frequently using the `grunt test` command.

## 7. Test Locally

As you're going along, you may find it helpful to view your new mod in the website.  To do so, switch back to the CraftingGuide repository, and add your new file name to the `DefaultMods` list in `./src/coffee/constants.coffee`.  It's often handy to open a second terminal window and run `grunt clean-watch` to continuously rebuild the website as you're working, but keep in mind that you'll need to restart the command if you happen to add a new file.  Recall that you local server should still be running at [http://localhost:8000](http://localhost:8000).

Test by crafting the various items in your mod, and walking through the steps to ensure everything makes 
sense.  In particular, you should look for:

* Do the proper images show up for each item?  If not...
  * Check that the item name is correct in the data file, and that the image file has the matching 
    slugified version of that name.
  * Check that the image file was copied to the `./dist/data/<mod_slug>/images` directory. If not, you 
    may need to rebuild your project using `grunt`.
  * If the item is gatherable, but not craftable, make sure you added it with the `gatherable: yes` 
    command even though it doesn't have any recipes.
* Do the recipes show each item in the correct place on the grid?  If not...
  * Check that the pattern's numbers are correct. Remember, it starts counting at 0, not 1.
  * Check that you added the right number of `.`s to position things in the right places.
  * Check that you spelled each item correctly in the `input` section
* Does anything show up in "Items you'll need" which shouldn't?  If so...
  * Check that the spelling is correct. If it's wrong, then you have a mistaken in an `input` or `tools` 
    command.
* Can you add everything (even non-craftable items) to the "Items you have" section? If not...
   * Make sure you added those items to the data file, even if they don't have recipes.

## 8. Submit a pull request

Finally, you're almost done!  Push your changes up to your fork of the `crafting-guide-data` repository, and [submit a pull request](https://help.github.com/articles/creating-a-pull-request/) which includes your work.  Someone will review your work, and will probably point out a few things to correct. Make those changes locally, and push them up to your fork just as you did with the original set of changes.  Once everything look good, you're changes will be integrated into the main repo.

## 9. Review in staging

All changes are first deployed to a staging site at [http://new.crafting-guide.com](http://new.crafting-guide.com) for testing.  When this is done, you'll be notified and asked to perform one last check.  If everything looks good, then simply reply that you're satisfied, and your changes will be promoted to the main site.