Creating a custom Drawable can be handy to group multiples sprites or shapes as one object.

`ns::Drawable` has 2 virtual methods to override : 
 - `sf::Vector2f getPosition()` : should return the position of the drawable
 - `ns::FloatRect getGlobalBounds()` : should return the *correct* global bounds of your drawable
 - `void draw(sf::RenderTarget&, sf::RenderStates) const` : the SFML draw method
 
Let's see an example, a custom drawable composed by a circle and a rectangle :

```c++
class MyDrawable : public ns::Drawable {
    sf::CircleShape circle;
    sf::RectangleShape rect;
public:
    MyDrawable() {
        circle.setRadius(10);
        circle.setOrigin(10, 10);
        rect.setSize({10, 20});
        setPosition(0, 0);
    }

    void setPosition(float x, float y) {
        circle.setPosition(x, y);
        rect.setPosition(x + 10, y - 10);
    }
    
    sf::Vector2f getPosition() override {
        return circle.getPosition();
    }
    
    ns::FloatRect getGlobalBounds() override {
        // compute the global bounds of circle and rect union
        ns::FloatRect circle_gb{circle.getGlobalBounds()};
        ns::FloatRect rect_gb{rect.getGlobalBounds()};
        float left = std::min(circle_gb.left, rect_gb.left);
        float top = std::min(circle_gb.top, rect_gb.top);
        float right = std::max(circle_gb.right(), rect_gb.right());
        float bottom = std::min(circle_gb.bottom(), rect_gb.bottom());
        return ns::FloatRect(left, top, right-left, bottom-top);
    }

    void draw(sf::RenderTarget& target, sf::RenderStates states) const override {
        target.draw(circle);
        target.draw(rect);
    } 
};
```

Then, you can add a MyDrawable object to a scene and see the result : 

```c++
auto* my_drawable = new MyDrawable();
my_drawable->setPosition(50, 50); 
scene->getDefaultLayer()->add(my_drawable);
```
