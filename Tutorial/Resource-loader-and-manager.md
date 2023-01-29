> Resource Manager and Loader are a part of the "reslib" module.

NasNas provides a simple way to load and access your resources (textures and fonts; audio and shaders not yet supported).

This can be done by using the `Res` class. Let's see how it is used with an example :

```c++
#include <NasNas/Reslib.hpp>
#include "Game.hpp"

int main() {
    // First thing to do is to load your resources
    // by specifying the folder name of your assets directory
    // This line will load every image (png, bmp or jpg) and every font (ttf) it can find 
    // in the "assets" directory and sub-directories
    ns::Res::load("assets");

    Game game;
    game.run();

    // Before exiting the program, make sure to free the memory
    // by calling Res::dispose()
    ns::Res::dispose();
}
```

Now that all our resources are loaded, we can use them. For the next example, let's suppose the assets
directory looks like this :

```
assets
├─ sprites
│  ├─ UI
│  │  └─ button.png
│  ├─ player.png
│  └─ enemy.png
└─ font.ttf
```

`Res::getTexture` and `Res::getFont` return references to the resource (respectively `sf::Texture&` and `sf::Font&`).

```c++
Game::Game() : ns::App("Title", 720, 480){
    auto& scene = this->createScene("my_scene");

    auto& camera = this->createCamera("my_camera", 0);
    camera.lookAt(scene);

    // create a Sprite using the player.png texture
    auto* player = new sf::Sprite(ns::Res::in("sprites").getTexture("player.png"));

    // you can access nested folders by chaining `ns::Res::in` calls
    auto* btn = new sf::Sprite(ns::Res::in("sprites").in("UI").getTexture("button.png"));

    // alternatively, you can directly specify the full path like this :
    auto* enemy = new sf::Sprite(ns::Res::getTexture("sprites/enemy.png"));

    // Create a Text using the font.ttf font
    auto* text = new sf::Text("Hello world", ns::Res::getFont("font.ttf"));

    // don't forget to add the drawables to a Scene layer
    scene.getDefaultLayer().add(player);
    scene.getDefaultLayer().add(enemy);
    scene.getDefaultLayer().add(text);
}
```

If you want to check which resources exactly where loaded, you can print the tree of your assets
folder using `Res::printTree()`.