* Clone the repository in your pythonanywhere bash terminal:

```
git clone https://github.com/PeARSearch/PeARS-federated.git  
```

* Create a virtualenv and install requirements:

```
mkvirtualenv --python=/usr/bin/python3.9 PeARS-federated
cd PeARS-federated
workon PeARS-federated
pip install -r requirements.txt
```

* Some changes will be needed to your *app/\_\_init\_\_.py* file, to make your paths compatible with the PythonAnywhere setup. We provide an alternative *app/\_\_init\_\_.py* template which you can use for deployment, under *app/\_\_init_for_pythonanywhere\_\_.py*. You should override the content into the original *app/\_\_init\_\_.py* like so: 

```
cd app
mv __init_for_pythonanywhere__.py __init__.py
```

* Go the Web App tab and select 'add a new Web app' and follow instructions. If you already have a Web app running, you may need to use a subdomain to host your app, e.g. pears-\<your username\>.pythonanywhere.com. Select 'manual configuration' and python3.9 as options.

* Under the heading 'Code', enter the path to your web app source code as required. If you installed PeARS-federated in your home directory, it will be something like */home/\<your username\>/PeARS-federated/*.

* Still under the heading 'Code', edit your wsgi file. You should delete the whole content of the file and replace it with something like this:

```
import sys
import os
from dotenv import load_dotenv

path = '<path to your installation directory>'
if path not in sys.path:
    sys.path.append(path)

project_folder = os.path.expanduser(path)  # adjust as appropriate
load_dotenv(os.path.join(project_folder, '.env'))

from app import app as application
```
* Under 'Virtualenvs', link to your virtualenv. The path should be similar to */home/<your_username>/.virtualenvs/PeARS-federated* if you used the *mkvirtualenv* method we showed above.

* Edit the section 'Static files'. You should add a URL */static/* and link it to your static directory, which will be something like */home/<your\_username>/PeARS-federated/app/static/*.

* We recommend to force https for your app by activating the relevant option at the bottom of the Web app page. 

* Let's now go to the top of the page and select 'Files' from the top menu. Navigate to the top directory of your installation and click on the *.env* file to edit it. Your *.env* contains all your 'secrets' for the application, so make sure to never push it to a publicly available repository. You will need to complete all fields, including new secret keys for your application, email address and email passwords.

* Then, open the *app/\_\_init\_\_.py* file and make sure to replace all instances of <your\_username> with your Python Anywhere username. (Also check the paths, in case you did not install PeARS-federated in your home directory.) You will also want to set your MAIL_DEFAULT_SENDER and MAIL_SERVER under 'configurations'. Finally, if you want your instance to be in another language than English, make sure to change the language code.

* Write a little intro for your instance at *app/static/intro.txt*.

* Upload an image with your logo at *app/static/assets/logo.png*.

* At this point, you should be able to go back to the Web tab of PythonAnywhere, and click on the green 'Reload' button. If all has gone well, you will see your site online at the address given on the Web tab. Try to sign up to the sign by clicking on 'Login', then 'Sign up'. Remember your username for the next step!

* Finally, set yourself as admin for this instance. From the Command Line Interface, do:

```
flask setadmin <your chosen username>
```
This step will allow you to access the database admin tab in the PeARS application.

## If you have your own domain name...

You need to follow some extra steps. 

* In the Web tab, rename the application to your domain name. A message will appears saying that you have not set up a CNAME. Copy the CNAME given by PythonAnywhere (something starting with 'webapp' followed by a number), and head over to your domain provider.

* Find the DNS configuration in the interface of your domain provider and change your CNAME to the one you have just copied. Make sure to add a dot (.) at the end of the name you pasted in.

* If you provider allows you to set up a bare domain, add a forwarding option from the bare domain (without 'www') to the www domain.

* Finally, go back to the Web tab of PythonAnywhere and set up HTTPS: Under 'Security, HTTPS certificate', choose 'Auto-renewed Let's Encrypt certificate' (unless you have your own certificate). And enable the 'Force HTTPS' option.