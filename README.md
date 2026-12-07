# Evolution-of-Machine-Learning-and-AI-_-Final-Capstone-Project

This project investigates whether a Physics-Informed Neural Network (PINN) can predict the cooling behaviour of a hot cup of coffee without using collected or downloaded training data. The study uses Newton's Law of Cooling to construct a physics-based learning objective and compares the resulting predictions with the analytical solution of the governing differential equation.
A conventional Artificial Neural Network (ANN), trained using synthetically generated examples, provides a benchmark for evaluating prediction accuracy, computational efficiency and generalisation.
The project considers a café owner who needs to estimate when a hot drink will reach a desired temperature. Model performance is assessed using prediction errors, inference time, model size and tests outside the training range.
The findings will help establish whether physics-informed learning offers a practical advantage for this simple temperature-prediction problem.

## Question
How does coffee temperature change over 60 minutes in a room at 22°C, and can a physics-informed neural network approximate this process without measured training data?

## Law
Newton’s law: dT/dt = -k(T - Ta). The analytical solution is T(t) = Ta + (T0 - Ta) exp(-kt). Assumed parameters: k = 0.05 min⁻¹, Ta = 22°C, T0 = 85°C. These are simulation assumptions, not measured values.

## How to run
Open the capstone notebooks in Google Colab. In Step 4 run Step 0, Part A, Part 1 (class example), then Part 2 (coffee cooling). Skip Parts 3 and 4. Keep the provided random seed. Dependencies include JAX, NumPy, SciPy, Matplotlib and scikit-learn.

## Results
At 30 minutes the analytical reference is 36.06°C. The success tolerance is 0.5°C. The earlier model result was 36.05°C. The model was trained using the differential equation, not measured temperatures.

## Capstone_step4 :
| Check | Result |
|---|---|
| New points | Biggest error 0.0334 at the checking points, 0.0336 at 1,000 new points |
| Must always be true | Holds at 100.0% of 2,000 moments |
| 20% wrong-law test | The answer moves by 3.66; the model's own score did not warn us |

**What the law leaves out:** Evaporation, airflow, cup material, coffee volume and variations in room temperatur
