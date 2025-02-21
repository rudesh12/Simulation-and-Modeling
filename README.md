# 1.6.2 SQM Space Classification: S Axis

- **Physical-conceptual**: Physical systems are part of the real world, for example, a fish or a car. Conceptual systems are made up of thoughts and ideas, for example, a set of mathematical axioms.
- **Natural-technical**: A natural system is a part of nature, such as a fish or a flower, while a technical system is man-made, such as a car or a machine. An example of a natural system is the predator-prey system, and a technical system is exemplified by the stormer viscometer.
- **Stochastic-deterministic**: Stochastic systems involve random effects, such as rolling dice or share prices. Deterministic systems, on the other hand, involve very little to no random effects, for example, mechanical systems like the planetary system or a pendulum. In a deterministic system, a state A is always followed by state B, while in a stochastic system, A may be followed by B, C, or other states unpredictably.
- **Continuous-discrete**: Continuous systems involve quantities that change continuously with time, such as sugar and ethanol concentrations in a wine fermenter. Discrete systems, on the other hand, involve quantities that change at discrete time intervals, such as the number of individuals in animal populations. Note that on the M axis, continuous systems can be represented by discrete mathematical statements and vice versa (e.g. a continuous formulation is used to describe the discrete predator-prey system).
- **Dimension**: Physical systems can be described using 1, 2, or 3 space variables depending on their spatial symmetries. The number of space variables is called the dimension of the system (1D, 2D, or 3D). For example, a 1D temperature distribution is computed for a metal bar, while a 3D temperature distribution is calculated for a cube of metal.
- **Field of application**: We can distinguish between chemical, physical, biological, and other types of systems based on their field of application.

# 1.6.3 SQM Space Classification: Q Axis

- **Phenomenological-mechanistic**: Discussed earlier.
- **Stationary-instationary**: Discussed earlier.
- **Lumped-distributed**: The wine fermentation model is an example of a lumped model as it does not use spatial coordinates. On the other hand, the computation of a 3D temperature distribution in a metal cube is based on a distributed model.
- **Direct-inverse**: If given input and system parameters, a model solves a direct problem. If, however, the model needs to ask for input or parameters, it solves an inverse problem.
- **Parameter identification**: If the model asks for parameters, it is also called a parameter identification problem. Examples include regression, neural network models, and fitting ODEs to data.
- **Control problem**: If the model asks for input parameters, it is a control problem, where the input needs to be controlled to generate the desired output.
- **Research-management**: Research models are used for understanding a system, while management models are used for practical problem-solving related to the system. Research models tend to be more complex and less manageable. The same mathematical equations can be part of either a research or management model, depending on the context. For example, the predator-prey model is a research model for understanding population oscillations and a management model for controlling populations.
- **Speculation-design**: Discussed earlier.
- **Scale**: Depending on the context, the model will describe the system on an appropriate scale. For example, it can be a microscopic or macroscopic model.

# 1.6.4 SQM Space Classification: M Axis

- **Linear-nonlinear**: Linear models use only addition/subtraction and multiplication with parameters for combining unknowns or their derivatives. Nonlinear models may involve multiplication of unknowns and the application of transcendental functions, offering more interesting solutions but being harder to solve.
- **Analytical-numerical**: In analytical models, system behavior can be expressed using mathematical formulas involving system parameters, allowing for qualitative studies of parameter effects. Numerical models, on the other hand, provide system behavior for specific parameter values.
- **Autonomous-nonautonomous**: An equation is autonomous if it does not depend explicitly on time, otherwise, it is nonautonomous.
- **Continuous-discrete**: In continuous models, independent variables can assume any value within a given interval. Discrete models, however, only allow for specific discrete values.
- **Difference equations**: Difference equations describe a quantity of interest as a sequence of discrete values, typically expressed as a recurrence relation where each term depends on previous terms. They are often used for discrete systems.
- **Differential equations**: Differential equations involve derivatives of an unknown function and are a key tool for setting up continuous mechanistic models.
- **Integral equations**: Integral equations involve the integration of an unknown function.
- **Algebraic equations (AEs)** involve standard algebraic operations such as addition, subtraction, and division. An example is regression equations.

Note that some categorizations of mathematical models overlap, for example, both phenomenological and mechanistic models can be lumped or distributed, stationary or instationary, and so on.
