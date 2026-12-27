# Quantum-state-simulations
Computational explorations of quantum states, gates, and measurements using Python and Jupyter Notebooks


## [Single_qubit_superposition](https://github.com/patelangel1724/Quantum-state-simulations/blob/main/Single_qubit_superposition.ipynb)

- A beginner-friendly quantum computing project using Python, Qiskit and Jupyter Notebook. I simulated a single qubit to see how closely 1000 measurements match the 50/50 probability predicted by the Hadamard Gate.


### How it works:
* Create a circuit with one qubit and one classical bit
* Apply Hadamard Gate to the qubit
* Measure the qubit and store the result in a classical bit
* Run the circuit 1000 times using Qiskit Aer

### Make it a coin flip (Additional)
- If intended to display the results as coin flip, relabel the counts after running the simulation 
coin_counts = {
    "Heads": counts.get("0", 0),
    "Tails": counts.get("1", 0)
}
