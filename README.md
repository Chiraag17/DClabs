# Divide & Conquer Visualizer

An interactive educational platform for visualizing Divide & Conquer algorithms with recursion trees and complexity analysis.

## Features

- **8 Supported Algorithms**: Merge Sort, Quick Sort, Matrix Multiplication (D&C), Strassen Algorithm, Min & Max Finding, Max Subarray Sum, Closest Pair, and Convex Hull.
- **Step-by-Step Animations**: Discrete steps for Divide, Conquer, and Combine phases.
- **Recursion Tree Visualization**: Real-time tree building using D3.js.
- **Complexity Analysis**: Recurrence relations and Master Theorem solver using KaTeX.
- **Interactive Inputs**: Custom data entry and random generation.
- **Modern UI**: Glassmorphism design with smooth transitions and dark theme.

## Architecture

- **Algorithm Logic**: Pure functions that generate a sequence of `Step` objects.
- **State Management**: React state for playback, current step, and input data.
- **Visualization**: Modular components for arrays, matrices, and geometry.
- **Math Rendering**: KaTeX for high-quality mathematical notation.
- **Animations**: Framer Motion for UI transitions and D3.js for tree layout.

## How to Run

1. Open the application in your browser.
2. Select an algorithm from the left sidebar.
3. Enter custom data or click "Random" to generate input.
4. Click "Run" to generate the animation steps.
5. Use the playback controls to step through the algorithm.
6. Switch between Visualization, Recursion Tree, and Statistics tabs to explore different aspects.

## File Structure

- `/src/algorithms`: Core algorithm implementations.
- `/src/components`: Reusable UI components and visualizers.
- `/src/utils`: Math and complexity utilities.
- `/src/types.ts`: TypeScript interfaces and types.
- `/src/constants.ts`: Algorithm metadata and pseudocode.
- `/src/index.css`: Global styles and glassmorphism theme.
