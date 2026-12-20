# Double Down & Out for Archipelago

[Download double_down_and_out.apworld](https://github.com/jordanquigg/doubledownandout_apworld/raw/refs/heads/main/double_down_and_out.apworld)

You'll need the [full game on Steam](https://store.steampowered.com/app/1113460/Double_Down__Out/). The demo doesn't support Archipelago.

Keep an eye on the top shelf in the shop. A card you buy there might send an item to a friend, and something they find in their game could unlock Act 2 for you.

## Joining a game

If your host has already made the room, you can join straight from Double Down & Out. The client is built into the game.

1. Go to **Play → Extras → Archipelago**.
2. Copy the server address and port from the room page into **Server**. It'll look something like `archipelago.gg:38281`.
3. Enter your **Slot name** exactly as it appears in the room. Leave **Password** blank unless your host gave you one.
4. Click **Connect**. Once you're connected, choose **Start** or **Continue**.

If you lose connection mid-run, you can keep playing. Your checks go through when you reconnect.

## Making your YAML

For the default settings, [download the starter YAML](https://github.com/jordanquigg/doubledownandout_apworld/raw/refs/heads/main/DoubleDownAndOut.yaml), change `YourName` to your slot name and send the file to your host.

To pick your own settings, open the [Archipelago Launcher](https://github.com/ArchipelagoMW/Archipelago/releases/latest), click **Install APWorld** and select `double_down_and_out.apworld`. You can also put the file in Archipelago's `custom_worlds` folder by hand.

Restart the launcher, open **Options Creator** and choose **Double Down & Out**. Enter your slot name, set your options and export the YAML for your host.

The default goal is to beat an Act 3 dealer once. If you'd rather hunt down a few different dealers across several runs, pick **Different Dealers** and set **Dealers Needed**. Bouncers don't count.

One setting worth checking is **Running Total**. By default you'll find it somewhere in Act 1. Pick **Start With** if you want to see your total from the first hand.

## Hosting

1. Install the APWorld as above. Put each player's YAML in your Archipelago `Players` folder.
2. Click **Generate** in the launcher. Custom worlds need to be generated locally.
3. Upload the ZIP from `output` to [Host Game](https://archipelago.gg/uploads), click **Create Room** and share the room link with your players.

For a solo game, put just your own YAML in `Players` and follow the same steps.
