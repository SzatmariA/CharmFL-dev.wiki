While debugging or trying out our patch we may need to run CharmFL without building it and installing it to our PyCharm IDE. 
We can do it with the following steps. 

1. You need to open IntelliJ and import the CharmFL directory.

2. You need to add a Run configuration to the project. 
![image](https://user-images.githubusercontent.com/17518412/156146316-89d2a2ce-f935-4afe-b94c-d81ed048b1ef.png)

3. Next you need to specify a Gradle build configuration
![image](https://user-images.githubusercontent.com/17518412/156146642-ccc74ad1-a126-41f0-9134-e3ca04ed2f38.png)

4. You need to specify the Gradle target, which needs to be ```runIde``` 
![image](https://user-images.githubusercontent.com/17518412/156146852-164ea353-7f2e-4eb0-aa01-4025c808648e.png)

5. Click OK and click on the ▶️ button

6. When it runs successfully, you get a PyCharm IDE

![image](https://user-images.githubusercontent.com/17518412/156147211-100eeaae-f3c6-4bfc-9f95-28103222f66e.png)

From here on you can create new projects or open existing ones and use PyCharm as is, however at the end of the menu bar you will see the CharmFL menu, which you will be able to use. 
![image](https://user-images.githubusercontent.com/17518412/156147515-8cd6069f-bf8e-43f9-a655-1b2a82e2d7e4.png)


