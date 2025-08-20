# CAT 1: Probability and Stochastic Processes

## Overview
This repository contains the complete solution for **DSA 8405 Probability and Stochastic Processes CAT 1** take-home assignment. The notebook provides detailed theoretical explanations, mathematical derivations, and Python implementations for all six questions.

## 📋 Assignment Details
- **Course:** DSA 8405 Probability and Stochastic Processes
- **Assignment:** CAT 1 (Take Home)
- **Total Marks:** 25 marks
- **Deadline:** 22nd August at 11:59 PM

## 🚀 Quick Start

### Prerequisites
```bash
pip install numpy matplotlib scipy seaborn jupyter
```

### Running the Notebook
1. Clone or download this repository
2. Navigate to the project directory
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook cat1.ipynb
   ```
4. Run all cells to see complete solutions

## 📚 Question Breakdown

### Question 1 (2 marks): Stochastic Process Fundamentals
- **Topic:** Definition and classification of stochastic processes
- **Content:** 
  - Clear definition of stochastic processes
  - Discrete-time vs continuous-time processes
  - Practical examples with visualizations

### Question 2 (5 marks): Biased Random Walk
- **Topic:** Random walk with drift analysis
- **Content:**
  - Mathematical derivation of E[Sₙ] and Var(Sₙ)
  - Explanation of drift phenomenon
  - Simulation and visualization of walk behavior

### Question 3 (5 marks): Gambler's Ruin Problem
- **Topic:** Classical probability problem
- **Content:**
  - Complete derivation for unequal probabilities (p ≠ q)
  - Special case analysis for fair game (p = 0.5)
  - Comparative analysis with visualizations

### Question 4 (3 marks): Markov Chain Theory
- **Topic:** Fundamental Markov chain properties
- **Content:**
  - Definitions: irreducibility, aperiodicity, stationary distribution
  - Existence and uniqueness conditions
  - Computational verification methods

### Question 5 (5 marks): Weather Markov Chain
- **Topic:** Applied Markov chain analysis
- **Content:**
  - Transition probability interpretation
  - Multi-step transition calculations
  - Stationary distribution computation
  - Convergence visualization

### Question 6 (5 marks): Ball Interchange System
- **Topic:** Complex state space modeling
- **Content:**
  - Complete state space analysis
  - Transition matrix construction
  - Detailed probability calculations
  - System behavior visualization

## 🛠 Technical Features

### Code Structure
- **Modular Functions:** Reusable functions for common calculations
- **Verification:** Built-in checks for mathematical accuracy
- **Visualization:** Clear plots and diagrams for concept illustration
- **Documentation:** Comprehensive comments and explanations

### Key Libraries Used
- `numpy`: Numerical computations and matrix operations
- `matplotlib`: Plotting and visualization
- `scipy`: Advanced mathematical functions
- `seaborn`: Statistical data visualization
- `fractions`: Exact fractional representations

## 📊 Visualizations Included

1. **Process Examples:** Discrete vs continuous-time processes
2. **Random Walk Simulation:** Drift demonstration with multiple paths
3. **Ruin Probability Curves:** Comparative analysis across different parameters
4. **Markov Chain Convergence:** State probability evolution over time
5. **Transition Heatmaps:** Visual representation of transition matrices
6. **State Diagrams:** Network representation of Markov chains

## 🔍 Mathematical Rigor

### Theoretical Foundation
- Complete mathematical derivations for all formulas
- Step-by-step proof explanations
- Boundary condition applications
- Eigenvalue analysis for stationary distributions

### Computational Verification
- Numerical validation of analytical results
- Monte Carlo simulations for verification
- Matrix power calculations
- Convergence demonstrations

## 📖 Learning Outcomes

After working through this notebook, you will understand:

1. **Stochastic Process Classification**
   - Discrete vs continuous-time processes
   - State space characteristics
   - Index set properties

2. **Random Walk Theory**
   - Expected value and variance calculations
   - Drift analysis and interpretation
   - Simulation techniques

3. **Gambler's Ruin Analysis**
   - Recursive probability equations
   - Boundary value problems
   - Fair vs unfair game dynamics

4. **Markov Chain Properties**
   - Irreducibility and aperiodicity
   - Stationary distribution existence
   - Long-run behavior analysis

5. **Applied Probability Modeling**
   - Real-world system modeling
   - Transition matrix construction
   - State space design

## 🎯 Usage Tips

### For Students
- Run cells sequentially for best understanding
- Modify parameters to explore different scenarios
- Use visualizations to build intuition
- Verify calculations manually for key examples

### For Instructors
- Each question is self-contained
- Code can be easily modified for different parameters
- Visualizations help explain complex concepts
- Solutions include both analytical and computational approaches

## 🔧 Customization

### Modifying Parameters
```python
# Example: Change random walk probabilities
p_plus = 0.7  # Modify win probability
p_minus = 0.3  # Modify loss probability

# Example: Adjust Markov chain size
N = 15  # Change gambler's target fortune
```

### Adding New Visualizations
```python
# Template for additional plots
plt.figure(figsize=(10, 6))
# Your plotting code here
plt.title('Your Title')
plt.xlabel('X Label')
plt.ylabel('Y Label')
plt.show()
```

## 📝 Notes

- All mathematical formulas are clearly derived
- Code follows minimal implementation principle
- Visualizations are publication-ready
- Solutions are verified through multiple methods

## 🤝 Contributing

If you find any errors or have suggestions for improvements:
1. Check calculations against theoretical results
2. Verify code output matches expected values
3. Ensure visualizations are clear and informative

## 📄 License

This educational material is provided for academic purposes. Please follow your institution's academic integrity guidelines when using this content.

---

**Happy Learning! 🎓**

For questions or clarifications, refer to the detailed explanations within the notebook cells.