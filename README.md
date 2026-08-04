# Psyzkaller

## Introduction
Psyzkaller is an advanced kernel fuzzing framework that extends Google's Syzkaller with innovative Syscall Dependency Relationship (SDR) learning capabilities. By leveraging N-gram models and RandomWalk sequence generation, Psyzkaller enhances test case quality, enabling deeper kernel exploration and more effective vulnerability discovery. This work is published in the paper——Psyzkaller: Improving Linux Kernel Fuzzing with Syscall Dependency Relationship Learning, which has been accepted by The 56th Annual IEEE/IFIP International Conference on Dependable Systems and Networks([link](https://dsn2026.github.io/cpaccepted.html#research)).


## Artifacts
Description of folders:

- `executor`: The low-level execution component running on the target system, responsible for efficiently executing generated syscall test programs and reporting execution results and coverage information.
- `pkg`: Encapsulates common functional modules and foundational libraries that support build management, authentication, storage, bisection, and other shared capabilities across the project.
- `prog`: Responsible for program representation, generation, mutation, minimization, and priority modeling.
- `sys`: Defines syscall descriptions, constant values, and type constraints for different operating systems and architectures, forming the foundation for test program generation and semantic modeling.
- `syz-ci`: Implements the continuous integration mechanism for kernel fuzzing, automating kernel builds, image preparation, job scheduling, and test workflow management.
- `syz-hub`: Provides state synchronization across multiple manager nodes, supporting collaborative scheduling and resource sharing in distributed fuzzing scenarios.
- `syz-manager`: Implements the core control logic of the fuzzing framework, coordinating virtual machine instances, executors, coverage collection, corpus management, and crash reproduction workflows.
- `syz-verifier`: Helps identify semantic deviations, compatibility issues, and potential defects.
- `tools`: Contains supporting tools and scripts for image creation, environment setup, etc.
- `vendor`: Stores the source code of third-party Go dependencies to ensure build stability, independence, and reproducibility.
- `vm`: Abstracts and implements multiple virtualization and execution backends, such as QEMU, and provides a unified interface for managing fuzzing runtime environments.


## Key Innovations
- Advanced SDR Learning: Utilizes N-gram statistical models to learn complex syscall dependencies from both the DongTing dataset and Syzkaller-generated corpus
- Intelligent Test Generation: Implements RandomWalk algorithm to generate syscall sequences that respect learned dependency constraints


## Quick Start
The setup process is straightforward, same as Syzkaller:

##### Install Go toolchain
```
wget https://dl.google.com/go/go1.23.2.linux-amd64.tar.gz
tar -xf go1.23.2.linux-amd64.tar.gz
export GOROOT=`pwd`/go1.23.2
export PATH=$GOROOT/bin:$PATH
```

##### Clone and build Psyzkaller
```
git clone https://gitee.com/gitee-user012/psyzkaller.git
cd psyzkaller
make
```

For complete environment setup instructions, including kernel compilation and disk image creation, please refer to the detailed guide in [setup.md](https://github.com/google/syzkaller/blob/master/docs/setup.md).
Psyzkaller maintains full compatibility with standard syzkaller configuration files. See this [configuration](https://github.com/google/syzkaller/blob/master/pkg/mgrconfig/testdata/qemu-example.cfg) for reference.
To run Psyzkaller:

```
./bin/syz-manager -psyzMode=NRD -DTJson=xxx.json -config=psyzkaller.cfg 
```

```
-psyzMode string
    psyzkaller's mode flag :
        N: enable psyzkaller's N-gram optimization.
        R: enable psyzkaller's RandomWalk optimization.
        D: enable psyzkaller's DongTing optimization. Need pretrain result xxx.json in workdir.
        e.g. psyzMode=DN: means enable DongTing and N-gram optimizations. 
        default: no optimization.
-DTJson string
    Pretrain result file name. 
```
