# How to Use Google Colab

**Important**: Please read the instruction carefully before using Google Colab.
- **Step 1:** Use the link provided by the instructor to get access to the lab material folder on Google Drive.

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup1.png?raw=true" width="800" alt="howto_colab_1">
</div>

   - You can find this folder (**CAMBAM_ML**) by clicking on the "Shared with me" tab on the left side of your Google Drive.

<div style="text-align:left">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup2.png?raw=true" height="300" alt="howto_colab_2">
</div>    

- **Step 2:** Add the shared folder to your Google Drive using right-click and "Add shortcut to Drive" option.

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup3.png?raw=true" height="500" alt="howto_colab_3">
</div> 

   - Make sure that the folder is added to **My Drive** and not subfolders.

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup4.png?raw=true" height="300" alt="howto_colab_4">
</div> 

- **Step 3:** Open the **CAMBAM_ML** folder in your Google Drive and open the each notebook file using Google Colab.

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup5.png?raw=true" width="700" alt="howto_colab_5">
</div> 

   - You can open the notebook file using right-click and "Open with" option.

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup6.png?raw=true" width="700" alt="howto_colab_6">
</div> 

- **Step 4:** You need to mount **CAMBAM_ML** folder on your Google Drive to access the data files.
   - You can mount the folder using the following code snippet or running the first cell in the notebook file.

   ```python
   from pydrive.auth import GoogleAuth
   from pydrive.drive import GoogleDrive
   from google.colab import auth
   from oauth2client.client import GoogleCredentials
   from google.colab import drive as outputDrive
   auth.authenticate_user()
   gauth = GoogleAuth()
   gauth.credentials = GoogleCredentials.get_application_default()
   drive = GoogleDrive(gauth)
   outputDrive.mount('/content/gdrive/', force_remount=True)
   ```
- Here you might get a warning message saying that the notebook was not authored by another author (organizer). You can ignore this message and continue.

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup7.png?raw=true" width="500" alt="howto_colab_7">
    <figcaption style="textalign: center; font-style: italic"> Notebook authorship message </figcaption>
</div> 

You also need to authenticate your Google account to access the data files on your drive.

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup8.png?raw=true" width="500" alt="howto_colab_8">
    <figcaption style="textalign: center; font-style: italic"> Check your personal Google credentials step 1 </figcaption>
</div>  

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup9.png?raw=true" width="400" alt="howto_colab_9">
    <figcaption style="textalign: center; font-style: italic"> Check your personal Google credentials step 1</figcaption>
</div>  

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup10.png?raw=true" width="400" alt="howto_colab_10">
    <figcaption style="textalign: center; font-style: italic"> Check your personal Google credentials step 1</figcaption>
</div>  

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup11.png?raw=true" width="500" alt="howto_colab_11">
    <figcaption style="textalign: center; font-style: italic"> Grant access to workshop on Google drive step 1</figcaption>
</div>  

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup12.png?raw=true" width="400" alt="howto_colab_12">
    <figcaption style="textalign: center; font-style: italic"> Grant access to workshop on Google drive step 2</figcaption>
</div>  

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup13.png?raw=true" width="400" alt="howto_colab_13">
    <figcaption style="textalign: center; font-style: italic"> Grant access to workshop on Google drive step 3</figcaption>
</div>  

- **Step 5:** Finally change the directory to **CAMBAM_ML** folder using the following code snippet or running the second cell in the notebook file.

<div style="text-align:center">
    <img src="https://github.com/aminakhshi/CAMBAM_ML/blob/main/misc/how_to/setup14.png?raw=true" width="500" alt="howto_colab_14">
    <figcaption style="textalign: center; font-style: italic"> Mounted data files message. Note Mount meesage in the bottom</figcaption>
</div>  

   ```python
   import os
   os.chdir('/content/gdrive/My Drive/CAMBAM_ML')
   print(os.listdir())
   ```
Now you should be able to see the list of files in the folder. You are ready to run the notebook file and access the data files.
