# Ex06 BMI Calculator
## Date: 20-12-26

## AIM
To develop a responsive and interactive Body Mass Index (BMI) Calculator using React that allows users to input their height and weight, and calculates their BMI to categorize their health status (e.g., Underweight, Normal, Overweight, Obese).

## DESIGN STEPS

### STEP 1: Initialize React Project

<li>Create a new React app using create-react-app.</li>
<li>Install React Router using:</li>
npm install react-router-dom

### STEP 2: Set Up Routing

Create routing structure with react-router-dom:

<li>Home route (/) – Intro or Navigation</li>

<li>BMI Calculator route (/bmi)</li>

<li>Result route (/result)</li>

### STEP 3: Design the BMI Form Page

<li>Create a form to accept Height (in cm or m) and Weight (in kg).</li>

<li>On form submit, navigate to the result page with entered values via URL query params or context/state.</li>

## STEP 4: Handle Input Validation

<li>Check if height and weight are valid numbers.</li>

<li>Optionally, show error messages for invalid inputs.</li>

### STEP 5: Perform BMI Calculation

<li>In the result component:

<li>Extract height and weight from the route (URL or passed state).</li>

<li>Apply the BMI formula:</li>

![image](https://github.com/user-attachments/assets/ec785506-c96b-489e-8783-fb1a5d36101a)
​
 
<li>Convert height from cm to m if needed.</li></li>

### STEP 6: Display Result

<li>Show calculated BMI.</li>

<li>Show category based on BMI range:

<li>Underweight, Normal, Overweight, Obese, etc.</li></li>

### STEP 7: Navigation Options

<li>Provide a button to go back to the BMI form to calculate again.</li>

### STEP 8: Enhancements

<li>Add styling using CSS or Tailwind.</li>

## PROGRAM
```

import React, { useState } from "react";
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  useNavigate,
  useLocation
} from "react-router-dom";
import "./App.css";

// Home Page
function Home() {
  return (
    <div className="container">
      <h1>BMI Calculator</h1>
      <p>Welcome to the Body Mass Index Calculator</p>
      <Link to="/bmi">
        <button>Calculate BMI</button>
      </Link>
    </div>
  );
}

// BMI Calculator Page
function BMICalculator() {
  const [height, setHeight] = useState("");
  const [weight, setWeight] = useState("");
  const [age, setAge] = useState("");
  const [error, setError] = useState("");

  const navigate = useNavigate();

  const handleSubmit = (e) => {
    e.preventDefault();

    if (
      height === "" ||
      weight === "" ||
      age === "" ||
      Number(height) <= 0 ||
      Number(weight) <= 0 ||
      Number(age) <= 0
    ) {
      setError("Please enter valid values.");
      return;
    }

    setError("");

    navigate("/result", {
      state: {
        height: Number(height),
        weight: Number(weight),
        age: Number(age)
      }
    });
  };

  return (
    <div className="container">
      <h1>BMI Calculator</h1>

      <form onSubmit={handleSubmit}>
        <label>Height (in cm):</label>
        <input
          type="number"
          value={height}
          onChange={(e) => setHeight(e.target.value)}
          placeholder="Enter height"
        />

        <label>Weight (in kg):</label>
        <input
          type="number"
          value={weight}
          onChange={(e) => setWeight(e.target.value)}
          placeholder="Enter weight"
        />

        <label>Age:</label>
        <input
          type="number"
          value={age}
          onChange={(e) => setAge(e.target.value)}
          placeholder="Enter age"
        />

        {error && <p className="error">{error}</p>}

        <button type="submit">Calculate</button>
      </form>

      <Link to="/">Back to Home</Link>
    </div>
  );
}

// Result Page
function Result() {
  const location = useLocation();
  const navigate = useNavigate();

  const data = location.state;

  if (!data) {
    return (
      <div className="container">
        <h2>No BMI data found</h2>
        <button onClick={() => navigate("/bmi")}>
          Go to Calculator
        </button>
      </div>
    );
  }

  const { height, weight, age } = data;

  // Convert height from cm to meters
  const heightInMeters = height / 100;

  // Calculate BMI
  const bmi = weight / (heightInMeters * heightInMeters);

  // Adult BMI categories are not used for people under 20
  let category = "";

  if (age < 20) {
    category =
      "Age-specific BMI interpretation is required.";
  } else if (bmi < 18.5) {
    category = "Underweight";
  } else if (bmi < 25) {
    category = "Normal range";
  } else if (bmi < 30) {
    category = "Overweight";
  } else {
    category = "Obesity range";
  }

  return (
    <div className="container">
      <h1>BMI Result</h1>

      <h2>Your BMI: {bmi.toFixed(2)}</h2>

      <h3>{category}</h3>

      {age < 20 && (
        <p>
          BMI interpretation for people under 20
          requires age- and sex-specific growth charts.
        </p>
      )}

      <button onClick={() => navigate("/bmi")}>
        Calculate Again
      </button>

      <br /><br />

      <Link to="/">Home</Link>
    </div>
  );
}

// Main App with Routing
function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/bmi" element={<BMICalculator />} />
        <Route path="/result" element={<Result />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```


## OUTPUT
<img width="1003" height="636" alt="image" src="https://github.com/user-attachments/assets/485fef6d-220c-472c-9acc-43a7f4e840b6" />




## RESULT
The BMI Calculator successfully takes user input for height and weight, performs the BMI calculation in real-time using React state and event handling, and displays the BMI value along with the corresponding health category.
