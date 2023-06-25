You have completed all the required steps to deploy our Application on IIS Server. Now, our application is almost ready to be accessible.

##  Remove `HTTP` Binding 

* Open `IIS Manager` Select your `SITE` then click `Bindings`. Now Select your domain where `Type` is `http` & `Port` is `80` then Remove this site -> Click `Close`

![image](https://user-images.githubusercontent.com/106147860/221405945-2e862aa7-efe0-48ce-a3af-6c2f0f72224c.png)

* After removing the `http` binding, `Restart` your Site

![image](https://user-images.githubusercontent.com/106147860/221405977-e5d47bff-1907-4646-92e8-aef74d4901fa.png)

* Now, Apply this on `Web` & `Api` Site too.

**Congratulations! You Have Successfully Deployed Your Application On IIS Server**

Now you can browse your application using the site URL you've mentioned. In this case: `https://staging-tuso.arcapps.org`

<img width="949" alt="Tuso11" src="https://github.com/exceltechltd/TUSO_Helpdesk/assets/110321226/0126c796-2b18-4854-b716-7d73b3dcbd58">
