Javasprict``
cat.setPosition(73, 90)
controller.moveSprite(cat, 100, 0)
cat.setStayInScreen(true)
info.setScore(0)
game.onUpdateInterval(500, function () {
    enemySprite = sprites.create(img`
        . . . . . . . . . . . . . . . . 
        . . . . . . . . . . . . . . . . 
        . . . . . . . . . . . . . . . . 
        . . . . e e e e e e e . . . . . 
        . . . e . . . . . . e . . . . . 
        . . . e e . . . . e e . . . . . 
        . . . e . . . e e . e . . . . . 
        . . . e e e e e e e e . . . . . 
        . . . . e e e e e . . . . . . . 
        . . . . e e e e e . . . . . . . 
        . . . . e e e e e . . . . . . . 
        . . . . . . . . . . . . . . . . 
        . . . . . . . . . . . . . . . . 
        . . . . . . . . . . . . . . . . 
        . . . . . . . . . . . . . . . . 
        . . . . . . . . . . . . . . . . 
        `, SpriteKind.Enemy)
    enemySprite.setPosition(randint(10, 160), 0)
    enemySprite.setVelocity(0, 50)
})
  Full Code (https://arcade.makecode.com/#editor)
[Cat.Invaders.zip](https://github.com/user-attachments/files/20428137/Cat.Invaders.zip)
email lj@liamjacksonhealth.org 