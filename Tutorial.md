```
SceneKit Tutorial: Block Stacking
```
The focus of this tutorial is Swift’s SceneKit, which allows developers to create 3D scenes in
their apps. This can be used for a variety of features, with the most common being games,
though it is also very useful for projects involving Augmented Reality. Swift has its own scene
editor built into XCode, allowing you to create and manipulate your 3D scene and code your app
all in one IDE, which is also true for SpriteKit, which is a 2D version of the SceneKit. SpriteKit
was also used in this tutorial to form an overlay.

To get started, all you need is the latest version of XCode, as well as Swift 5. SceneKit,
SpriteKit, and Metal are all built-in features of XCode, so there is no need to download any
additional dependencies.

Steps:

1. Create a new XCode project, selecting the “Game” option under the iOS tab. Give the project a name, then under Game Technology, select SceneKit.
2. A Game comes with a default scene called “ship.scn” under the “art” dropdown in the leftsidebar. Delete this file along with the “texture.png” file underneath it, then go into the GameViewController.swift file and delete all references to “ship.scn”, leaving line 18, which we will change later.
3. Next, right click on “art” and select New File, this will create a new SceneKit Scene for you to use. Name this scene “MainScene”
4. Inside the Scene Editor for MainScene, add a new “Box” object named “base”. We will be using this box as our “floor,” so it should be placed low enough that it doesn’t take up too much of the camera. It should look similar to the below. The box’s size can be changed in the Attribute Inspector on the right. The box I used was sized as 7 width 1 height 9 length.

![](https://cdn.discordapp.com/attachments/901893138942165078/968221942815547394/img0.JPG)

5. Once the box is created and in place, add some other objects onto
    the screen, taking care to make sure they are placed in a
    horizontal line across the floor. These objects should all be scaled
    down between 0.25 and 0.5 under “Scale” in the Node Inspector.
    Make sure to use the same value for x, y, and z.
6. After all the objects have been placed, we will run the app to make
    sure we can see them. To do this, we first need to go into the
    GameViewController and change line 18 from
       let scene = SCNScene(named: “art.scnassets/ship.scn”)
    To
       let scene = SCNScene(named: “MainScene.scn”)
    You will also need to drag MainScene out of the art section, as there is a bug in this version of XCode which will make MainScene impossible for the compiler to find if it remains in the art section.
7. Select iPhone11 as your device and run the emulator. You should see your scene and be
    able to tap on things, but not able to move anything.


8. Now, we want to add the ability to move our objects, so we are going to add the following pan handler function to our GameViewController.

```
@objc
func handlePan(panGest: UIPanGestureRecognizer) {
    guard let view = view as? SCNView else {return}
    let location = panGest.location(in: self.view)
    switch panGest.state {
        case .began:
        guard let hitNodeResult = view.hitTest(location, options:nil).first else {return}

        lastPanLocation = hitNodeResult.worldCoordinates
        panStartZ = CGFloat(view.projectPoint(lastPanLocation!).z)
        draggingNode = hitNodeResult.node
    case .changed:
        let location = panGest.location(in: view)
        if (panStartZ == nil) {return}
        let worldTouchPosition =
        view.unprojectPoint(SCNVector3(location.x, location.y, panStartZ!))

        let movementVector = SCNVector3(
        worldTouchPosition.x - lastPanLocation!.x,
        worldTouchPosition.y - lastPanLocation!.y,
        worldTouchPosition.z - lastPanLocation!.z
        )

        let name = draggingNode?.name
        if (name == "base") {break}
        draggingNode?.localTranslate(by: movementVector)
        self.lastPanLocation = worldTouchPosition
    default:
        break
    }
}
```
9. After adding the code from the previous step, there will be some errors until you add the
    variable declarations to your GameViewController class. The variables should be
    declared as follows:
```
       var panStartZ: CGFloat?
       var draggingNode: SCNNode?
       var lastPanLocation: SCNVector3?
```
10.Now, you should be able to run your app and move all your objects
    except the base box. With this accomplished, we will move onto
    adding some basic physics to our scene.
11.Go to MainScene and select one of your objects, then navigate to
    the Physics Inspector by clicking on the spring on the right sidebar.
    From the type dropdown menu, select Dynamic. Set the mass of
    your object to 1 or less, then up the Collision Detection Threshold,
    Category Mask, Collision Mask, and Contact Mask to 1. Under 
    Physics Shape near the bottom, select the correct shape for your
    object and set the scale to be the same scale as the scale of your
    object. You should then navigate to the Scene Inspector and, under
    Physics, change the y value for gravity to -0.5 and the speed to 3.

![](https://cdn.discordapp.com/attachments/901893138942165078/968221943281119233/img1.JPG)

12.Repeat Step 11 for all objects except the base object, which will
    have its mass set to 0. Run the app and make sure the collision is
    working properly, though the addition of the physics will make the
    pan handling be a bit glitchy.
13.Now that we have physics on our objects, we don’t want to lose
    them to the void, so we will be adding three invisible Plane objects
    to act as walls, one on each side of our base. They should be child
    nodes of base, so when you add them add them by dragging them
    to base in the Scene Graph. They should be named backWall,
    leftWall, and rightWall, respectively.
14.Change the size of each Plane to be 5 width and 8 height. The rotation of each can be
    adjusted by changing the Euler values in the Node Inspector. The following are the
    appropriate Euler values for each node:
       backWall: 0, -0, -
       leftWall: -90, -0, -
       rightWall: -90, -0, 90
    Adjust the position of the planes until they are three connected walls, as shown in the image
    below.
![](https://cdn.discordapp.com/attachments/901893138942165078/968221943583100978/img2.JPG)
15.Add physics to the planes as described in Step 11, making sure to set their mass to 0.
16.Now that the walls are in place, we need to make sure that we cannot move them. To do
this, go into GameViewController and inside the handlePan() function, find the line
if (name == "base") {break}
and change it to

if (name == “base” || name == “backWall” || name == “rightWall”
|| name == “leftWall”) {break}
17.After running the app to make sure the walls are not movable, head back into
MainScene and navigate to the Node Inspector. Make sure to uncheck the Visibility box
for each wall to make sure they will be invisible.
18.Now that the main function of our Black Stacking game is complete, we will add a simple
SpriteKit overlay that tells us the name of an object when we tap on it. To do this, go to
File -> New -> New File and create a new Swift File named OverlayScene.
19.Inside OverlayScene, import SpriteKit and create the OverlayScene class, making sure
to extend SKScene as follows:
class OverlayScene: SKScene

20.Inside our class, we want to create a node to act as a label for our game. To do this we
will create a variable called objLabel of type SKLabelNode, which should be an explicitly
unwrapped optional.
21.Next, we will add an initialization function that will set up our overlay and position our
label. It should look like this:

```
override init(size: CGSize) {
super.init(size: size)

self.backgroundColor = UIColor.clear

self.objLabel = SKLabelNode(text: "")
self.objLabel.fontName = "DINAternate-Bold"
self.objLabel.fontColor = UIColor.white
self.objLabel.fontSize = 24
self.objLabel.position = CGPoint(x: size.width/2, y: size.height/7 + 4)

self.addChild(self.objLabel)
}
```
This will cause an error, but when the error pops up, there will be an option to have
XCode fix it for you by adding in a required init function.
22.Now that we have our SpriteKit scene coded, all we have to do is add it to our
MainScene. To do this, head into GameViewController and import SpriteKit. Then, create
a variable called overlay:
```
var overlay : OverlayScene!
```
23.Next, insert the following line of code just after the scene declaration:
```
self.overlay = OverlayScene(size: self.view.bounds.size)
```
Then, around line 55, right afterscnView.scene = scene add this line:
```
scnView.overlaySKScene = overlay
```
This will make sure our overlay shows up over our main scene when we run the
app—though there isn’t anything to see at the moment.
24.All that’s left is to make sure our label is updated when an object is tapped, which can be
accomplished by adding the following line of code after the declaration ofresultin the
handleTap() function of GameViewController:
```
self.overlay.objLabel.text = result.node.name
```
25.That was the last real step. Now, if you run the app you should be able to tap on objects
and see their names, as well as drag them around and stack them!
This tutorial is meant to help you create a basic iOS game that allows you to move 3D objects
around a screen. This barely scratches the surface of all the features involved in SceneKit and
SpriteKit, with our main focus being the SceneKit. In addition to using default objects, you could
also add your own 3D objects and animations, as well as particle and force systems that affect
your objects. SceneKit can be further implemented to create functional buttons that affect your
scene, and the scene itself can be constrained and make use of additional camera features.
The full code can be found on GitHub.


### Sources:

[Combining the Power of SpriteKit and SceneKit](https://code.tutsplus.com/tutorials/combining-the-power-of-spritekit-and-scenekit--cms-24049)

[Dragging Objects in SceneKit and ARKit](https://medium.com/@literalpie/dragging-objects-in-scenekit-and-arkit-3568212a90e5)

[SceneKit 3D Programming for iOS: Getting Started](https://www.raywenderlich.com/23483920-scenekit-3d-programming-for-ios-getting-started)

[SceneKit](https://developer.apple.com/scenekit/)

[SpriteKit](https://developer.apple.com/spritekit/)

[Metal](https://developer.apple.com/metal/)


