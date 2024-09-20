Open your Actor that you want to optimize! In my example, I will open the AI Character!

![image](https://github.com/user-attachments/assets/b11514c4-16da-4515-9296-9da93316d7a9)


![line](https://github.com/user-attachments/assets/079ccd36-4104-44f4-87f9-4e55a3a040cd)

Now add the SO component (SOComponent)

![image](https://github.com/user-attachments/assets/8832c074-8e07-4ad8-8dca-8d39bdcca789)

![image](https://github.com/user-attachments/assets/8d20c56b-f49d-45fe-b249-5e0d54ef0664)

![line](https://github.com/user-attachments/assets/079ccd36-4104-44f4-87f9-4e55a3a040cd)

In the Details panel you can now find the settings, I'll talk about them in the next step! 

![image](https://github.com/user-attachments/assets/e1be4715-83a4-4ae2-8ced-bbcf46aff654)

![line](https://github.com/user-attachments/assets/079ccd36-4104-44f4-87f9-4e55a3a040cd)

Go to **Event Grapth**, and navigate to **Event BeginPlay**

![image](https://github.com/user-attachments/assets/5b724996-2877-4145-9861-88f15a5976c0)

![line](https://github.com/user-attachments/assets/079ccd36-4104-44f4-87f9-4e55a3a040cd)

Register the components you want to optimize! In SignificanceMultiplier usually specify 1.0, if the value is lower - then this component will have a higher frequency! For example, I want CharacterMovement to have a higher update rate so that AI movement is smoother! The frequency of animation updates for SkeletalMesh is not that important, so we'll leave it at 1.0!

![image](https://github.com/user-attachments/assets/e487cbee-615d-48f3-b8ae-25432f31ebca)

![line](https://github.com/user-attachments/assets/079ccd36-4104-44f4-87f9-4e55a3a040cd)

Activate is not called automatically, so you must call it manually or set bAutoActivate to true in the SO component settings

![image](https://github.com/user-attachments/assets/da833e78-f109-4909-bb37-cf8a76b58dd4)

You can also call Deactivate to temporarily disable Significance for registered components!


