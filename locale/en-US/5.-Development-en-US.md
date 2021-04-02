## How to code

### Peparation
Please prepare your `Microsoft Visual Studio 2019`, then download `cmake`
### Build up a new index
Run the following under the index:
```shell
md build
```
(c)
### Configure Cmake
Enter the `build` index then run:
```shell
cmake ..  -DCMAKE_BUILD_TYPE=Release
```
### Compilation
Run under the `build` index
```shell
cmake --build   . --config Release
```
Wait for compilation, create `trapdoor-mod.dll` at `Release`

> Only the `Release`can be used, not the  `Debug` version

## Develop

> **Reference only**

### Structure of index

This is how the index looks:
```
├─api  //No actual function, mainly ports for BDS under the index
│  ├─block   //blocks related ports
│  ├─commands  //commands analyse
│  ├─entity   //entities ports
│  ├─exexpermental  
│  ├─graphics  //graphics ports
│  ├─include
│  ├─lib   //hook related
│  ├─math  
│  ├─tools  //tools-related
│  └─world //world-running ports
├─doc
├─img
├─include
├─mod   //the implement of functions
│  ├─config  //trapdoor-config related
│  ├─function 
│  ├─hopper
│  ├─player
│  ├─spawn
│  ├─tick
│  └─village
└─test
```
### Creating personal mod with trapdoor's api
1. Write a new branch to `trapdoor::BDSMod`
```cpp
    class TrapdoorMod : public trapdoor::BDSMod {
}
```
2. Initialise the mod target from`dllmain.cpp`
```cpp
trapdoor::BDSMod *createBDSModInstance() {
    return new mod::TrapdoorMod();
}

void mod_init() {
    initConsole();
    // trapdoor::initLogger("trapdoor.log", false, true, true);
    trapdoor::initLogger("trapdoor.log", true, false, false);
    auto *mod = createBDSModInstance();
    trapdoor::initializeMod(mod);
    mod::TrapdoorMod::printCopyRightInfo();
}
```
3. Choose`ServerLevel::tick` in `GameTick.cpp`as the target of initializing
```cpp
THook(
        void,
        MSSYM_B1QA4tickB1AE11ServerLevelB2AAA7UEAAXXZ,
        trapdoor::Level * serverLevel
) {


    if (!trapdoor::bdsMod) {
        L_ERROR("mod is nullptr");
    }
    if (!trapdoor::bdsMod->getLevel()) {
        trapdoor::bdsMod->setLevel(serverLevel);
        trapdoor::bdsMod->asInstance<mod::TrapdoorMod>()->initialize();
    }
}


```
If there is time available, there may ba a change of releasing a more detailed tutorial

Words from the one who translates: Sorry for potential unclear or non-professional wording as I do not have coding related background