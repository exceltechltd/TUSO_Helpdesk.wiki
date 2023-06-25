# Deploy Application in Server

**Now login to server with your following Credentials `{Username & Password}` which you have already provided. You can simply login with your default Application `Remote Connection` for `Windows` and `Remmina` for `Linux`**

# Let's get started 

* Browse your directory -> `C: -> inetpub -> wwwroot` Create a `Folder` with name `ETL-TUSO.Rdp`.

* Create `2` More `Folders` named- `ETL-TUSO.API` and `ETL-TUSO.WEB`.

* `Copy` all release files one by one which we have already published in our projects path `bin\Release\net6.0\publish` and `Past` over the directory which we just now created.  

![354117216_659031175592180_8141803802931481800_n](https://github.com/exceltechltd/TUSO_Helpdesk/assets/110321226/9241e353-58ca-455a-bc55-e2f15d85b2b5)

# Configure Apps Connectivity 

**Configure RDP Apps**

* Open your `appsettings.json` file from `ETL-TUSO.Rdp` Apps and update database connection with your credential which you have already completed on `Configure Database` this part.

<img width="645" alt="tuso13" src="https://github.com/exceltechltd/TUSO_Helpdesk/assets/110321226/86100325-d874-40a4-8454-ae448cec51b5">


**Configure API Apps**

* Open your `appsettings.json` file from `ETL-TUSO.API` Apps & update api connection `Base Url` with your `domain` name which is used to run `Rdp` Applicaiton.

<img width="824" alt="tuso113" src="https://github.com/exceltechltd/TUSO_Helpdesk/assets/110321226/68c9e74e-465d-4736-8ee4-cfb25f453fe5">


**Configure WEB Apps**

* Before publishing your project, open `.env` file from the `React` project & update api connection `Base Url` with your `domain` name which is used to run `API` Applicaiton.

![tuso112](https://github.com/exceltechltd/TUSO_Helpdesk/assets/110321226/fee60408-b43e-4f2c-b853-8d9a0156bc40)

# Create Site In IIS Manager

* Open your `IIS Manager`  the Expand `Sites`.

* To add new site `Right Click` on `Sites` -> `Add Website`.

![image](https://user-images.githubusercontent.com/92359442/182019879-ab9289ea-e0e4-45f3-a1d9-8358e9da1d18.png)

* Enter Site Name -> `Tuso-Rdp`.

* Define Physical path -> `C:\inetpub\wwwroot\tuso\rdp`.

* Host Name for RDP -> `staging-tuso.rdp.arcapps.org`.

![354129275_292286239901230_531680679062358077_n](https://github.com/exceltechltd/TUSO_Helpdesk/assets/110321226/0afd8bea-c9a0-440c-aca6-1193626bb249)


* Click `OK`.


* **Follow the same process for `API` And `Web` Apps**.

* * Host Name for API -> `staging-tuso.api.arcapps.org`.

* * Host Name for WEB -> `staging-tuso.arcapps.org`.

* Now you will get view like this on your `IIS Manager`.

![353768496_825219135888432_1865782044981731698_n](https://github.com/exceltechltd/TUSO_Helpdesk/assets/110321226/e68e8c32-ce0e-4849-a976-dcb7081a7d99)

![353708527_993550978484450_8909629017726616065_n](https://github.com/exceltechltd/TUSO_Helpdesk/assets/110321226/b1937cae-75d9-4b9f-897d-7526745addaa)

# Handel Error

If you got any kind of error that related on Deployment you can simply study on [this](https://www.c-sharpcorner.com/article/deploy-asp-net-core-to-iis-by-visual-studio/) article & try to figure it out.
