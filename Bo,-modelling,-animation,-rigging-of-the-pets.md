**Modelling:**

2 dogs. For our game, we need cat and dog models. I decided to start with making one from scratch for the dogs. Since this is my first time with modelling and animating an animal I decided to look for tutorials online. The tutorial I found was perfect for me since it helped me to learn how to model an animal step by step. The first dog model is the one that we have used in the user tests. Since we have 3 dog sizes: small, medium and large the idea was to first create one model with rigging and animation and scale it to fit the 3 types so that we have at least one working dog mode for each type. Then I started working on a model for smaller dogs as well to add some variation to our game since the more unique our dogs are the easier it will be for the player to relate to them. I created one bigger dog model and one for a smaller dog.  

* https://www.youtube.com/watch?v=Emj5nKTqhAk&t=11s
![image](https://user-images.githubusercontent.com/54839709/65264813-b8077680-db0f-11e9-961a-26850108ae50.png)
![image (1)](https://user-images.githubusercontent.com/54839709/65264812-b76ee000-db0f-11e9-9115-9bba224e20fa.png)
Then I started working on the cat model, this went easier after working on the dog since I had made some hours with Maya already for this project. I used the same tutorial as before but this time to make a cat model. When the model was done I placed it aside to focus on rigging and animating the dog. 


![image (4)](https://user-images.githubusercontent.com/54839709/65264814-b8077680-db0f-11e9-8d39-efd684edde8c.png)
![image (3)](https://user-images.githubusercontent.com/54839709/65264815-b8077680-db0f-11e9-9d44-938849b95c7e.png)
![image (2)](https://user-images.githubusercontent.com/54839709/65264810-b76ee000-db0f-11e9-9ae6-2c2d079e4a6f.png)

**rigging and animation:**

This was the first time that I worked on rigging and animating a model created in Maya. It is something that I wanted to learn and this project was the perfect occasion for me to pick it up. In order help myself learn about rigging and animating I looked for a tutorial online and consulted various teachers when I ran into problems. correctly rigging and animating proved a bit difficult but in the end, I made it work.

* https://www.youtube.com/watch?v=gvCirAoTKpg

Correctly rigging and animating proved a bit difficult but in the end, I managed it after I learned about Weight painting which you use to tell the model and rig about which parts of the model move simultaneously. This made animating the model a lot easier for me.

My project partner Kaj lend me the Walt Disney book on animation which helped me to get a better grasp on how cats and dogs walk and how their bone structure is built. This book was a great help since it visualised the complete walking cycle. However, creating a good looking walking animation was difficult since I was unable to make them look natural from scratch. This was because of a problem I ran into regarding the IK handles since some of them wouldn’t move the way I intended them to. This is why I consulted Herman on the matter and he taught me about making the IK handles sticky. This sort of sets a bottom or ground layer for the model. this means that when a model is moved down and the paws hit the grid or ground the legs will bend since they detect that a bottom had been hit. This made my life a lot easier and my walking animation a lot smoother and more realistic.  We implemented it into our unity project and after a few Unity adjustments, we now had our dogs actually walking around, in an extremely happy fashion. 

* ![image](https://user-images.githubusercontent.com/54839709/65264813-b8077680-db0f-11e9-961a-26850108ae50.png)


Next up was an idle animation for the dog sitting going from a standing to sitting position. This seemed easy to me after creating the walking animation. However, when I made the dog sit down its knees would bend inwards no matter what I tried. Then Mark told me about a twist option that I had overlooked that easily fixed this problem. 

![image (5)](https://user-images.githubusercontent.com/54839709/65313567-dbc0d000-db94-11e9-9255-3d9cc41505b7.png)

Then I worked on the jumping animation, I made the dog jumping from the standing position. I had the same problem with the knees, so I changed that.

![image (6)](https://user-images.githubusercontent.com/54839709/65313565-dbc0d000-db94-11e9-9d94-dde2717364eb.png)

Now it was time to work on implementing the rigging and animation that I made into the other models. My idea was to save time by recycling the rigging and animation on smaller models. I tried switching the existing rig to the other models and placing the other models into the existing animation. However, this did not work since when you export an animation the IK handles are worked into it making it impossible to adjust them. 

This brought me back to Mark that suggested that I tried working with pole vectors, this didn’t work either however since the other models had different bone structures. Which made the animations look weird. Not an option. Besides my efforts, it seems like recycling is not an option.

At this point in time, there are 3 days left to finish the project and it will simply take me to much time to recycle the existing rigging and animation to the other models I created. This is why I have decided to place my focus on rigging and animating the cat model. Since it is important that we have at least one working cat and dog model which is the base requirement for our game. When I have time left I will try to do the same for the other models. If this is not possible within the scope of the project I still wish to finish working on the other models so that I can add them to my portfolio. 

For the cat model I used a reference picture of a cat skeleton to see where the bending points are, I used the same methods that I used for making the dogs. This went pretty well. Because I couldn't reuse the rig and animations, I rigged the cat all over again and made new animations.

This is the first time that I tried my hand at rigging and animation my own models and I am happy with the results so far even though I have not managed to get as much work done as I hoped.
