# ALUtron - 4-bit ALU Simulator

![ALU Simulator Preview](display.png)

A visual and interactive 4-bit Arithmetic Logic Unit (ALU) simulator built with React. This educational tool helps users understand digital logic operations by providing an intuitive interface to experiment with binary arithmetic and logic operations.

## ✨ Features

- **Interactive Visual Interface**: Drag-and-drop interface built with ReactFlow
- **Real-time Simulation**: See ALU operations in real-time with animated connections
- **Multiple Operations**: Support for AND, OR, and ADD operations
- **4-bit Binary Inputs**: Full 4-bit binary input support for both operands
- **Carry Operations**: Proper carry-in and carry-out handling for addition
- **Visual Logic Gates**: Interactive representation of logic gates and components
- **Educational Guide**: Step-by-step operation guides for learning

## 🛠️ Tech Stack

### Frontend

- **React 19.1.0** - Modern UI framework
- **TypeScript** - Type-safe development
- **Vite** - Fast build tool and development server
- **ReactFlow 11.11.4** - Interactive node-based diagrams
- **Tailwind CSS 4.1.6** - Utility-first CSS framework
- **ESLint** - Code linting and formatting

### Development Tools

- **Vite** - Frontend bundling and development
- **TypeScript 5.8.3** - Static typing
- **ESLint** - Code quality and consistency

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ and npm

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd ALUtron
   ```

2. **Frontend Setup**

   ```bash
   cd frontend
   npm install
   ```

### Running the Application

1. **Start the Development Server**

   ```bash
   cd frontend
   npm run dev
   ```

   Application will run on `http://localhost:5173`

2. **Open your browser** and navigate to `http://localhost:5173`

## 🎮 How to Use

1. **Set Input Values**: Click on the input nodes to toggle between 0 and 1 for both 4-bit operands (A and B)
2. **Select Operation**: Use the selector nodes to choose between:
   - `00`: AND operation
   - `01`: OR operation
   - `10/11`: ADD operation
3. **Set Carry-In**: Toggle the carry-in bit for addition operations
4. **View Results**: The output nodes will display the 4-bit result and carry-out (for addition)
5. **Visual Feedback**: Watch the animated connections show data flow through the ALU

## 🔧 ALU Operations

### Supported Operations

- **AND (00)**: Bitwise AND operation between inputs A and B
- **OR (01)**: Bitwise OR operation between inputs A and B
- **ADD (10/11)**: 4-bit binary addition with carry-in and carry-out

_Note: All ALU operations are performed client-side using JavaScript logic._

## 📁 Project Structure

```
ALUtron/
├── frontend/                 # React TypeScript frontend
│   ├── src/
│   │   ├── components/       # React components
│   │   │   ├── diagram/     # Diagram-specific components
│   │   │   ├── gates/       # Logic gate components
│   │   │   └── nodes/       # Node components
│   │   ├── hooks/           # Custom React hooks
│   │   ├── styles/          # CSS styles
│   │   └── types.ts         # TypeScript type definitions
│   └── package.json
├── display.png              # Preview image
└── README.md
```

## 🎯 Educational Value

This simulator is designed for:

- **Computer Science Students** learning digital logic design
- **Electronics Enthusiasts** exploring ALU functionality
- **Educators** teaching binary arithmetic and logic operations
- **Anyone** curious about how computers perform basic operations

## 🔮 Future Enhancements

- [ ] Additional ALU operations (XOR, NAND, NOR)
- [ ] 8-bit and 16-bit ALU support
- [ ] Step-by-step execution mode
- [ ] Save/load circuit configurations
- [ ] More detailed educational content
- [ ] Performance metrics and timing analysis

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the ISC License.

---

**ALUtron** - Making digital logic accessible and interactive! 🔧⚡
