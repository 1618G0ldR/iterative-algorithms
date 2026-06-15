# Iterative Algorithm Explorer

A modern website for exploring and visualizing complex, iterative algorithms used to compute mathematical constants and functions.

## Features

✨ **Multiple Algorithms**
- **Borwein Quartic Algorithm** - Quartically convergent (4x digits per iteration)
- **Chudnovsky Algorithm** - One of the fastest pi algorithms (~14 digits per term)
- **Arithmetic-Geometric Mean (AGM)** - Quadratically convergent, used for elliptic integrals

🔢 **Arbitrary Precision Arithmetic**
- Powered by Decimal.js
- Customize precision from 10 to 1000+ decimal places
- Both decimal and symbolic output formats

📊 **Interactive Visualization**
- Step-by-step iteration tracking
- Real-time convergence metrics
- Correct digit counting compared to actual values
- Expandable detail views for each iteration

## Getting Started

### Prerequisites
- Node.js 16+
- npm or yarn

### Installation

```bash
git clone https://github.com/1618G0ldR/iterative-algorithms.git
cd iterative-algorithms
npm install
```

### Development

```bash
npm run dev
```

Opens at `http://localhost:3000`

### Build for Production

```bash
npm run build
```

## Project Structure

```
src/
├── algorithms/          # Core algorithm implementations
│   └── index.js        # BorweinQuartic, Chudnovsky, AGM classes
├── components/         # React components
│   ├── AlgorithmSelector.jsx
│   └── AlgorithmSelector.css
├── utils/
│   └── formatter.js    # Decimal and symbolic formatting
├── App.jsx            # Main app component
├── App.css
└── main.jsx           # React entry point

index.html             # HTML template
vite.config.js        # Vite configuration
package.json          # Dependencies and scripts
```

## Algorithm Details

### Borwein Quartic
An efficient algorithm that quadruples the number of correct digits with each iteration.

```
a_{n+1} = (a_n + b_n) / 2
b_{n+1} = √(a_n * b_n)
t_{n+1} = t_n - p_n * (a_n - a_{n+1})^2
p_{n+1} = 2 * p_n
π ≈ (a_n + b_n)^2 / (4 * t_n)
```

### Chudnovsky
Converges at approximately 14 correct digits per term, one of the fastest known pi algorithms.

```
1/π = 12 * Σ((-1)^k * (6k)! * (13591409 + 545140134k)) / ((3k)!(k!)^3 * 640320^(3k + 3/2))
```

### Arithmetic-Geometric Mean
Used for computing pi via Gauss-Legendre algorithm and various elliptic integrals.

```
a_{n+1} = (a_n + b_n) / 2
b_{n+1} = √(a_n * b_n)
AGM(a, b) = lim(a_n) = lim(b_n)
```

## How to Use

1. **Select Algorithm** - Choose from Borwein, Chudnovsky, or AGM
2. **Set Precision** - Specify decimal places (10-1000)
3. **Set Iterations** - Choose number of iterations to compute
4. **Click Compute** - Start the calculation
5. **View Results** - See decimal approximations, correct digits, and detailed values

## Technologies

- **React 18** - UI framework
- **Decimal.js** - Arbitrary-precision arithmetic
- **Vite** - Fast build tool and dev server
- **JavaScript ES Modules** - Modern module system

## Performance

- Borwein: Excellent for high-precision results (few iterations needed)
- Chudnovsky: Best for very high precision (1M+ digits)
- AGM: Good convergence, useful for theoretical exploration

## Future Enhancements

- [ ] Bailey–Borwein–Plouffe formula for hexadecimal digits
- [ ] Machin-like formulas
- [ ] Performance benchmarking
- [ ] Export results to CSV/JSON
- [ ] Graphical convergence visualization
- [ ] Symbolic math output (roots, fractions)
- [ ] WebWorker support for large computations

## License

MIT

## References

- [Borwein's Algorithms](https://en.wikipedia.org/wiki/Borwein%27s_algorithm)
- [Chudnovsky Algorithm](https://en.wikipedia.org/wiki/Chudnovsky_algorithm)
- [Arithmetic-Geometric Mean](https://en.wikipedia.org/wiki/Arithmetic%E2%80%93geometric_mean)
- [Decimal.js Documentation](https://mikemcl.github.io/decimal.js/)
