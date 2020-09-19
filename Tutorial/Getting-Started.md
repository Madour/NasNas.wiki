In this tutorial, we will create a small game to learn how to use NasNas.

> NasNas is built on top of SFML. If you are not familiar with SFML, I suggest
> you to read its [documentation](https://www.sfml-dev.org/documentation/2.5.1/) and 
> [tutorials](https://www.sfml-dev.org/tutorials/2.5/#graphics-module) first.

## Creating a basic application

To create an application, you have to create a class derived from `ns::App`.

To do this, create `Game.hpp` under `include` and `Game.cpp` under `src`.
Don't forget to add these files (and any other file you will create) to CMakeList.txt.

Define a class named `Game`, and make it inherit from `ns::App`.

`ns::App` class provides 2 virtual methods you have to implement in your own `Game` class.

- `void onEvent(const sf::Event& event)` : this method is called everytime an event occurs.
- `void update()` : this method is usually called at least one time every frame, game logic is usually written here.

Your `Game.hpp` file should look like this:
```c++
#pragma once
#include "../NasNas.h"

class Game: public ns::App {
public:
    Game();
    void onEvent(const sf::Event& event) override ;
    void update() override ;
```
and `Game.cpp` : 

```c++
#include "Game.hpp"

// Game constructor initializes ns::App with 
// window title, window width and window height parameters
Game::Game() : ns::App("Title", 720, 480)
{}

// close the window when the X button is clicked 
void Game::onEvent(const sf::Event& event) {
    if (event.type == sf::Event::Closed)
        getWindow().close();
}

// nothing to do in update for now
void Game::update() {}
```

`ns::App` constructors can take multiple arguments, like resolution, view width and height, fps, ups.
Check the [documentation](https://madour.github.io/NasNas/doc/classns_1_1App.html#a5b4aee8a2a32359501df326af750c6ec) for more details.

Now, you need to run the application. In `main.cpp`, create an instance of `Game` and call
its `run()` method.

```c++
#include "Game.hpp"

int main() {
    // construction the game and running it
    Game game;
    game.run();
    return 0;
}
```

### Configuring your application

The application can be configured from the main before creating it.

`ns::Config` is the configuration namespace that allows to do this. It contains 3 classes :
`ns::Config::Window`, `ns::Config::Inputs`, `ns::Config::Physics`.

Note that `ns::Config::Window` must be modified *only* in the main. Changes in `ns::Config::Window` made after
the App is initialized will not be taken into account.

Let's add some configurations : 

```c++
#include "Game.hpp"

int main() {
    // configuring application window
    ns::Config::Window::title = "Title";
    ns::Config::Window::size = {720, 480};
    ns::Config::Window::framerate_limit = 60;
    ns::Config::Window::cursor_visble = false;
    ns::Config::Window::vertical_sync = true;

    // constructing the game and running it
    Game game;
    game.run();
    return 0;
}
```

Now that the application is configuring, we don't need to initialize `ns::App` in `Game`constructor.
It will be automatically initialized using `ns::Config` data.

```c++
// Game.cpp : Game constructor. 
// ns::App is initialized automatically using ns::Config data
Game::Game()
{}
```

See the [documentation](https://madour.github.io/NasNas/doc/classns_1_1Config.html) for more informations about `ns::Config`.


### Design of the framework

NasNas relies often on smart pointer, which are useful to automatically delete objects when
they are no more used. To avoid deleting already deleted objects and thus avoid crashes in your 
application, there are some precautions to take :

* If a method name starts with `add`, it means the pointer passed as argument will be managed by the framework.
It means you must not delete manually that pointer.

* Some methods return a raw pointer. Don't do anything fancy with them like deleting or 
making them shared.
