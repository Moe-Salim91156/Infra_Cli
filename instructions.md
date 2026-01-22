## project idea 

    ## 1. yaml file that contains meta data for infra tools that often get coupled together
    ## 2. by applying this yaml file the cli will run/control this infra

    ## 3. requiremnts (DOD) : 
        a. read yaml file that conatains tools
        b. apply the tasks for each infra tool



## possible design , first look: 
    
    entry point -> yaml file parser into structs -> task runner

    -> interfaces maybe
    -> state aware -> this tasks has been done. 
    -> Infra ID -> allows copy of infra 


## file structure

    ## 1. cmd/main.go -> entry point.
    ## 2. tasks/tf , tasks/docker, tasks/etc.... 
    ## 3. 
