To Come

## Blocks Dataset

Block world task and dataset were introduced by Bisk et al., 2016. In Misra et al., 2017 we introduced an additional simulator developed using Unity3D for interactive experiments. The dataset and simulator can be downloaded with CIFF (please see README.md) for more details. 

### Dataset Files:
The train, test and dev files can be accessed at:

1. [Training data Json file](http://clic.nlp.cornell.edu/resources/Misra-EMNLP-2018/Dataset_and_Simulators/simulators/blocks/Assets/trainset.json)

2. [Development data Json file](http://clic.nlp.cornell.edu/resources/Misra-EMNLP-2018/Dataset_and_Simulators/simulators/blocks/Assets/devset.json)

3. [Test data Json file](http://clic.nlp.cornell.edu/resources/Misra-EMNLP-2018/Dataset_and_Simulators/simulators/blocks/Assets/testset.json)

### Dataset File Format:
The block world files are in JSON format. You can think of JSON as similar to python dictionary. If you are unfamiliar with JSON then please [see this link](https://beginnersbook.com/2015/04/json-tutorial/). Each file contains a list of JSON strings where each string contains the following fields:

* **decoration**: Either logo or digits. Logo problems have logos of various companies and digits have digits on them.
* **shape_params**: color or pattern on different sides of a single block.

* **notes**: Contains the data for a task involving creating MNIST digits from a completely scrambled position. This itself contains several instructions. Each note further consists of:

    * **type**: Is either A0, A1 or A2. A0 includes instructions that move only block from one position to another. It consists of a single step in the process of creating the MNIST digit pattern. A1 includes moving several blocks and consists of a sequence of steps. A2 contains instruction for the entire task of creating the MNIST digit pattern. We only experimented with A0 instructions. A1 and A2 instructions are much more challenging and remain an open problem.

    * **start**: Agent starts at this index, at the beginning of instruction, in the sequence of steps leading to the creation of the MNIST digit pattern.

    * **finish**: Agent ends at this index in the sequence of steps leading to the creation of the MNIST digit pattern. For A0 tasks, finish = start + 1 since the agent completes only a single step.

    * **notes**: Contains a sequence of instructions that take the agent from the start step to the finish step of that task. They can be thought of as paraphrase to an extent although they might use a different trajectory with the same common goal state.

    * **users**: M-Turk ID of the users who wrote the instructions (in that order).

### Block World Simulator:

The simulator file and support files are available for the Linux system [here](http://clic.nlp.cornell.edu/resources/Misra-EMNLP-2018/Dataset_and_Simulators/simulators/blocks/). The main build file is [this](http://clic.nlp.cornell.edu/resources/Misra-EMNLP-2018/Dataset_and_Simulators/simulators/blocks/retro_linux_build.x86_64). The CIFF code launches these builds internally and connects them to the agent using socket connection so you don't have to worry about it. 

The block world build was created using [Unity3D game engine](https://unity.com/). Please find the Unity3D source file for the block world [here](https://github.com/clic-lab/blocks/tree/master/BlockWorldSimulator). We use the Unity3D community edition which is made publicly available for free.


## LANI Dataset

To Come

## CHAI Dataset

To Come

## Touchdown Dataset

To Come