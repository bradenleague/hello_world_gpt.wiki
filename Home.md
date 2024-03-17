# Welcome to the hello_world_gpt wiki!

## Example001:
This example demonstrates how to use the OpenAI API to generate a unique 'Hello, World!' message that incorporates the current system time, date, and OS version.

The `platform` module from Python is used to gather system information such as the operating system, its version, the machine type, and the processor. This information is stored in a dictionary by the `get_system_info` function.

The `get_unique_hello_world` function then uses this system information, along with the current time and date, to craft a unique prompt. This prompt is passed to the OpenAI API, which generates a creative 'Hello, World!' message based on the provided context.

By modifying the prompt with dynamic information about the system, this example teaches how to generate context-specific outputs from the OpenAI API.

## Example002:
This Python script, `example002_hello_random.py`, generates a unique 'Hello, World!' message using the OpenAI API, incorporating the current system time, date, and OS version. The unique aspect of this script is that it also randomly selects a color from a predefined list and prints the message in that color in the terminal.

The `get_random_color_code` function picks a random color from a dictionary of ANSI escape codes and returns the code and color name. This color is then used in the main function to print the generated 'Hello, World!' message in the terminal with the chosen color.

## Example003:
This Python script, `example003_determinative_random.py`, demonstrates the concept of deterministic randomness by generating a unique 'Hello, World!' message using the OpenAI API. The uniqueness of the message is determined by a set of randomly chosen parameters: the current time, date, a randomly chosen planet, and a randomly generated mech name.

The randomness in this script is deterministic because it's based on a seed value. This means that if you run the script multiple times with the same seed, you'll get the same results.

The `random.choice` function is used to select a planet from a predefined list. The `generate_mech_name` function generates a random mech name. These random elements, along with the current time and date, are used to create a unique prompt.

This prompt is then passed to the OpenAI API's chat model (gpt-3.5-turbo), which generates a creative 'Hello, World!' message based on the provided context. The message is assumed to be sent from the mech to the chosen planet, and the travel time of the message (calculated based on the speed of light) is also included in the prompt.

This script demonstrates how to use deterministic randomness to generate unique prompts for the OpenAI API, and how to use the API's chat models to generate creative outputs based on these prompts.



# Note(WIP):
on macOS 14.4 you seemingly need to do 
```python3 -m venv env```
