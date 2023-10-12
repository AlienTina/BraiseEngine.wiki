## Creation:
`Scene scene = new Scene()`  
`Scene scene = new Scene(string name)`  
`Scene scene = new Scene(List<GameObject> gameObjects, string name)`  

### Usage:
* `Scene.gameObjects`(List<GameObject): A list of every GameObject included within a scene.  

* `Scene.Name`(string): Currently unused. Will be used when switching between scenes.  

* `Scene.FindGameObject(string name)`(GameObject): Used to find a GameObject within a scene of a certain name.

* `Scene.FindGameObjects(string name)`(List<GameObject>): Used to find multiple GameObjects within a scene of a certain name.

* `Scene.Update(GameTime)`(function): Gets called every frame. Used to cycle through the update methods of every GameObject.

* `Scene.Draw()`(function): Handles rendering. Used to cycle through the draw methods of every GameObject.