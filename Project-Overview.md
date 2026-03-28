TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.

# Overview
### Goal
Create an embedded system that identifies specific bird calls in real-time and triggers hardware responses based on the detected species.

### Motivation
To demonstrate low-latency audio processing on an optimized, custom Linux distribution using Buildroot, combining kernel-space driver development with user-space ML inference on a resource-constrained ARM platform.

### Project Description
A custom-built Linux distribution (Buildroot) that listens for bird calls using ALSA, extracts mel-spectrogram features, runs inference via a TFLite model (BirdNET), and triggers species-specific hardware alerts via a custom kernel character driver (/dev/birdclassifier).

### Challenges
Managing audio capture latency, optimizing mel-spectrogram and TFLite inference performance on an embedded ARM CPU, and ensuring precise synchronization between kernel-space hardware alerts and user-space audio processing.

### Block Diagram:
`Add Image`

# Target Build System
***Buildroot***

# Hardware Platform
***Platform:*** Raspberry Pi 4 (1 GB RAM minimum)  

***Buildroot Support:*** The Raspberry Pi 4 is natively supported in Buildroot via the raspberrypi4_64_defconfig configuration targeting aarch64.  

### Hardware Requirements:
- Raspberry Pi 4 (borrowed from department — 1 unit)
- USB microphone module (capable of 16 kHz, 16-bit mono PCM capture via ALSA)
- LEDs and/or LCD for hardware alert output (connected via GPIO)
- MicroSD card (16 GB+) for the Buildroot image


# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
***We will be using a kernel character driver (aesdchar as a structural reference) adapted from prior course assignments. The driver (/dev/birdclassifier) will:***
- Accept write() calls from user space containing a species result string (e.g. "robin:0.94")
- Respond to the write by asserting a GPIO output (LED/buzzer) via gpiod_set_value()
- Support ioctl and/or wait_event so a separate monitor process can block on read() and be woken when a new classification result arrives
- Be registered via register_chrdev() and expose standard file_operations (open, read, write, ioctl, release)


# New Content
***Content discussed in class but not included in previous assignments:***
- GPIO control from kernel space using the gpiod API (gpio_request, gpiod_set_value, gpio_free)
- Kernel wait_queue_head_t and wait_event_interruptible for blocking user-space reads

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:

This project is being completed by a group of two members:

| **Team Member**       | **Responsibility**                                                                 |
|------------------------|------------------------------------------------------------------------------------|
| **Atharv More**      | - Task1 - Task2 - Task3 |
| **Shruti kalyankar**   | - Task1 - Task2 - Task3 |

**Contact**:  
Atharv More – *atharv.more@colorado.edu*  
Shruti kalyankar – *Shruti.Kalyankar@colorado.edu*

# Schedule Page
TBD: Include link to shared schedule wiki page below.