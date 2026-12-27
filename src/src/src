import React, { useState } from "react";

export default function App() {
  const [form, setForm] = useState({
    name: "",
    age: "",
    education: "",
    income: "",
    category: "",
    state: "Karnataka"
  });

  const [result, setResult] = useState(false);

  const handleChange = (e) => {
    setForm({ ...form, [e.target.name]: e.target.value });
    setResult(false);
  };

  const checkEligibility = (e) => {
    e.preventDefault();
    setResult(true);
  };

  return (
    <div className="min-h-screen bg-blue-50 p-6">
      <div className="max-w-2xl mx-auto bg-white rounded-2xl shadow-lg p-8">
        <h1 className="text-3xl font-bold text-blue-800 text-center">
          Scholarship & Government Scheme Checker
        </h1>

        <p className="text-center text-gray-600 mt-3 mb-8">
          Find scholarship opportunities based on your details.
        </p>

        <form onSubmit={checkEligibility} className="space-y-4">
          <input
            className="w-full border p-3 rounded-lg"
            name="name"
            placeholder="Student Name"
            value={form.name}
            onChange={handleChange}
            required
          />

          <input
            className="w-full border p-3 rounded-lg"
            type="number"
            name="age"
            placeholder="Age"
            value={form.age}
            onChange={handleChange}
            required
            min="1"
            max="100"
          />

          <select
            className="w-full border p-3 rounded-lg"
            name="education"
            value={form.education}
            onChange={handleChange}
            required
          >
            <option value="">Select Education</option>
            <option>10th</option>
            <option>12th</option>
            <option>Diploma</option>
            <option>Undergraduate</option>
            <option>Postgraduate</option>
          </select>

          <input
            className="w-full border p-3 rounded-lg"
            type="number"
            name="income"
            placeholder="Annual Family Income (₹)"
            value={form.income}
            onChange={handleChange}
            required
            min="0"
          />

          <select
            className="w-full border p-3 rounded-lg"
            name="category"
            value={form.category}
            onChange={handleChange}
            required
          >
            <option value="">Select Category</option>
            <option>General</option>
            <option>OBC</option>
            <option>SC</option>
            <option>ST</option>
            <option>EWS</option>
          </select>

          <select
            className="w-full border p-3 rounded-lg"
            name="state"
            value={form.state}
            onChange={handleChange}
          >
            <option>Karnataka</option>
            <option>Other State</option>
          </select>

          <button
            type="submit"
            className="w-full bg-blue-700 text-white p-3 rounded-lg font-bold hover:bg-blue-800"
          >
            Check Eligibility
          </button>
        </form>

        {result && (
          <div className="mt-6 p-4 bg-blue-50 rounded-lg">
            <h2 className="text-xl font-bold text-blue-800">
              Application Details
            </h2>
            <p className="mt-2">Name: {form.name}</p>
            <p>Age: {form.age}</p>
            <p>Education: {form.education}</p>
            <p>Annual Income: ₹{form.income}</p>
            <p>Category: {form.category}</p>
            <p>State: {form.state}</p>
            <p className="mt-3 text-orange-700 font-semibold">
              Details submitted. Actual scholarship eligibility must be
              checked against the official scheme requirements.
            </p>
          </div>
        )}
      </div>
    </div>
  );
}
