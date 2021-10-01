# How to make a map?
## start making the map
- in the game, you need to open the editing menu by pressing the `Enter` key
1. select an empty map
    1. press `M` then press the number keys to select a level then end whit pressing `Enter` (recommended level 30+)
2. start making the map
    - You have a list of Tiles listed whit the key and what that does and what icon that have
### You want a Tile that doesn't exist?
So currently I'm working on a system to make you able to use customer tiles
1. you need to have a code editor
    - Recommendations
    1. Visual studio code
2. you need to download the code or clone this repository
    1. Command to close whit git `git clone https://github.com/zaze06/TextGame.git`
3. now you make a new c# class
    - example Tile
```CSharp
using System
namespace TextGame.Tiles
{
    public class TestTile : CustomTile
    {
        public ConsoleKey getPlaceKey(){
            return ConsoleKey.B;
        }
        public string getDevIcon(){
            return "B";
        }
        public string getIcon(){
            return "B";
        }
        public int getId(){
            return 30;
        }
        public ConsoleColor getColor(){
            return ConsoleColor.DarkGray;
        }
        public void playerOnTop(int x, int y, Game game){
            if(!game.makeMap){
                game.playerX = (int)(new Random().NextDouble()*20);
                game.playerY = (int)(new Random().NextDouble()*20);
            }
        }
        public string placeTile(bool dev){
            if(dev) return getDevIcon();
            return getIcon();
        }
    }
}
```
    - this will generate a tile that has 
    1. id of 30
    2. icon 'B'
    3. color dark gray
    4. placement key 'B'
    5. puts the player on a random position when stept on
    6. returned the device when you are making a map and icon when you're playing the map
4. How do I now use the tile in my map?
    1. open the file `getMaps.cs`
    2. in the switch statement before `defualt:` add `case [one largen then the one before]: Game.customeTiles = new customeTile[]{new [your tiles class name]()}; return new int[20, 20];`
    4. now when you open the game by running `run.bat` the game should boot right up and now when you are on that level that you specified for the `case` you will have your customer tile
5. If I like your tile I might add it as an official tile and use it :)
