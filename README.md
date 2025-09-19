🚀 How to Use

    Load the Script: Copy the code into a Programmable Block on your ship.

    Configuration: In the script, find the CONFIGURATION section at the top.

        TURRET_NAME: Change this to the exact name of the turret you want to use as a sensor (e.g., "Autocannon Turret Left"). Any combat turret will work.

        LCD_NAME: Change this to the exact name of the Text Panel (LCD) you want to use for displaying the data (e.g., "Main Bridge LCD").

    Run the Block: Compile and run the Programmable Block. It will automatically update every few seconds.

🎯 Features

    Target Info: Displays the name, type, distance, and velocity of the current target.

    Signature Analysis: Estimates the size of the target's bounding box and classifies it into a size class (Small, Medium, Large, or Capital).

    Simple & Efficient: The script is lightweight and runs with low power consumption, making it ideal for any ship size.

    Plug-and-Play: Just name your blocks correctly, and the script handles the rest. No complex setup required.

📝 Notes

    This script does not control your turret. It only reads information from it. The turret's AI or your manual control will still dictate its behavior.

    The script uses the main turret's target. If your turret is set to "AI" mode and "target everything," this script will cycle through those targets.

    The size classification is based on the diagonal of the target's bounding box, which is a reliable way to get an idea of its overall dimensions.

Enjoy! If you have any questions or suggestions, feel free to reach out
