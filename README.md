# Human Reaction Time Analyzer with LCD, ADC, Timer, UART & Interrupts  

## Description  
This project demonstrates a **reaction time measurement system** using the **STM32F103C6** microcontroller.  
The system uses a **push-button** and a **potentiometer-based random delay** to generate stimuli. A **16x2 LCD (LM016L)** shows prompts and final results, while a **hardware timer** measures the user’s reaction speed. The measured reaction time is also transmitted to a PC terminal over **UART** for logging and analysis.  

## Key Features  
- **LCD Prompts & Results:** Guides the user with instructions and displays final reaction time clearly  
- **Random Delay Generation:** Uses ADC input from a potentiometer to introduce a randomized wait before stimulus  
- **Accurate Timing:** Timer2 counts user response time in milliseconds  
- **Button Interrupts:** External interrupt ensures precise and fast capture of button press events  
- **UART Logging:** Sends reaction time results to PC terminal for record-keeping and monitoring  
- **Proteus Simulation:** Fully tested on Proteus with interactive switch, potentiometer, and LCD  

## Folder Structure  
- `Program/` : STM32 source code (`.c` files)  
- `Simulation/` : Proteus project file (`.pdsprj`)  
- `README.md` : Project documentation  

## Technologies Used  
- Microcontroller: **STM32F103C6 (Blue Pill)**  
- Display: **16x2 LCD (LM016L)**  
- Input: **Potentiometer (ADC for random delay), Push-button (EXTI interrupt)**  
- Communication: **USART1 → PC/Terminal (USB-TTL)**  
- Timer: **Timer2 for reaction time measurement**  
- Simulation: **Proteus**  

## How It Works  
1. LCD prompts user: *“Press button…”*.  
2. User presses button → system waits for a random delay (0.5s–3s) based on potentiometer ADC value.  
3. LCD displays *“GO!”* → timer starts counting.  
4. User presses button again → timer stops, and reaction time is captured.  
5. Result is shown on LCD and simultaneously sent via UART to PC/terminal.  
6. System resets after a delay and gets ready for next measurement.  

## Author  
Developed by Shubham Tripathi  
