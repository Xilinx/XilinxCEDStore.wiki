_### Contact Xilinx for how to enable this feature. Write an email to : 'danielm@xilinx.com'_

A Vivado example design needs a board to run in vivado. The board files are present in XilinBoardStore and added as dependency in corresponding CED xitem.    

# Vivado Tcl Flow to install example designs and dependent board files 

### Set the download path to the xhub
```tcl
set_property LOCAL_ROOT_DIR {/home/my_ced_store} [xhub::get_xstores Vivado_example_project]
set_property LOCAL_ROOT_DIR {/home/my_board_store} [xhub::get_xstores xilinx_board_store]
```

### Get the initial meta data files
```tcl
xhub::refresh_catalog [xhub::get_xstores Vivado_example_project]
xhub::refresh_catalog [xhub::get_xstores xilinx_board_store]
```

### Install all or selected xitems
```tcl
xhub::install [xhub::get_xitems *myexample*]
```

### How to access installed example designs/board files in project flow ?
```tcl
set_param ced.repoPaths [get_property LOCAL_ROOT_DIR [xhub::get_xstores Vivado_example_project]]
set_param board.repoPaths [get_property LOCAL_ROOT_DIR [xhub::get_xstores xilinx_board_store]]
```
The param ced.repoPaths should point to the download location where vivado example designs are downloaded. The CED infra will parse the location pointed by ced.repoPaths and populate example designs in vivado.


# Other Tcl Commands 

### Get the list of xitems available in the store
```tcl
xhub::get_xitems
You can run "report_property" on individual object to see list of properties e.g
report_property [lindex [xhub::get_xitems] 0]
```

### Uninstall all or selected xitems
```tcl
xhub::uninstall [xhub::get_xitems *myexample*]
```

### Update all or selected xitems
```tcl
xhub::update [xhub::get_xitems *myexample*]
```
***