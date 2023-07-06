To compile the project successfully:

1. Make your changes in the STM32 Cube IDE and in the TouchGFX Designer
2. Make sure all your changes are saved
3. Generate the project in the TouchGFX Designer
4. Compile the project in STM32CubeIDE

Generating the project in TouchGFX Designer is important because it generates many referenced files that the project is depending on. When you edit the .IOC file and regenerate the project with the STM32CubeIDE, it erases these files and the project is no longer able to compile.