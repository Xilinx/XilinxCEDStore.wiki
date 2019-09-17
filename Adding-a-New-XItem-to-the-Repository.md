**Important information about Git branch in this document**

Although most of the contributions typically target the *master* branch, the actual branch accepting contributions depends on the Vivado release and needs to be checked on this [page](Current-Branch-for-Contribution).

_In this document, the Git branch can be refereed as *master* or *\<branch\>* but the exact [Git branch name](Current-Branch-for-Contribution) should be used for all the Git commands of this document._

***

### 1. Create and develop your example design
The expectation is that you have already developed the example and are ready to contribute to xilinx ced store.

Note: Additional information about Creating new example design can be found inside the [Vivado Design Suite User Guide](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2018_1/ug986-vivado-tutorial-implementation.pdf)(UG986)

***

### 2. Copy new developed example design inside cloned repo

**Note:** If you have not already cloned the repository, then clone the latest repository and appropriate branch. 
[Setup up the Local Repository](https://github.com/Xilinx/XilinxCEDStore/wiki/Initial-Setup-Flow-for-the-Contributor)

```bash
cd <WORKING_DIR>/MY_GIT_REPO1/XilinxCEDStore
#Create a sub-directory for your company
mkdir <WORKING_DIR>/MY_GIT_REPO1/XilinxCEDStore/ced/<MY_COMPANY>
#Create a sub-directory for your newly developed example design
mkdir <WORKING_DIR>/MY_GIT_REPO1/XilinxCEDStore/ced/<MY_COMPANY>/<MY_NEW_EXAMPLE_SHORT_NAME>
#Copy your example inside
cp -r <MY_DEVELOPED_EXAMPLE>/* <WORKING_DIR>/MY_GIT_REPO1/XilinxCEDStore/ced/<MY_COMPANY>/<MY_NEW_EXAMPLE_SHORT_NAME>/
```

***

### 3. Create the Xitem json metadata File for new example
The xitem json is used by the CED Store engine. It includes the list of brief details about example design along with revision history, author and so forth. The xitem JSON is saved under the example directory and is named xitem.json

To generate a new xitem.json file, use the following python script:

[Utility-script-to-create-xitem-file-from-design-xml](https://github.com/Xilinx/XilinxCEDStore/wiki/Utility-script-to-create-xitem-file-from-design.xml)

_Typical Command Usage :_

```bash
cd <WORKING_DIR>/MY_GIT_REPO1/XilinxCEDStore

#Type 'python ./utility/generate_xitem_json.py --help' for more details.

python ./utility/generate_xitem_json.py --design_file ./ced/<MY_COMPANY>/<MY_NEW_EXAMPLE_SHORT_NAME>/design.xml --output_file ./ced/<MY_COMPANY>/<MY_NEW_EXAMPLE_SHORT_NAME>/xitem.json --company_display_name <OWNER_COMPANY_DISPLAY_NAME> --company_url <OWNER_COMPANY_DISPLAY_NAME> --author <OWNER_NAME_FOR_THIS_EXAMPLE>

ls ./ced/<MY_COMPANY>/<MY_NEW_EXAMPLE_SHORT_NAME>/xitem.json
```

***

### 4. Test your xitem in Vivado ( Optional Step )
Now before sending your changes in a pull request, optionally you can validate the local changes.
Below steps ensures that your newly created example xitem gets loaded and detected by the Vivado.

follow :  [Appowner Testing Pull Request](https://github.com/Xilinx/XilinxCEDStore/wiki/Appowner-Testing-Pull-Request)

***

### 5. Submit and Generate a pull request for the changes

```bash
cd <WORKING_DIR>/MY_GIT_REPO1/XilinxCEDStore
git checkout <branch>
git add .
git status
git commit -m "message for the change"
git push
```

Once your changes are submitted to your cloned repository.  Generate the pull request from your cloned repo. XilinxCEDStore gatekeepers automatically gets a notification and they will review and submit your changes. 
Check '[how to generate pull request](https://help.github.com/articles/about-pull-requests/)' for more details.
