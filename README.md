# React Weather Chart

A React application that fetches the five-day forecast for a city from the OpenWeatherMap API and plots the temperature with Chart.js.

## Features

- City search for the five-day forecast.
- Temperature line chart, recreated on each search and cleaned up when the component unmounts.
- Status messages for a missing API key or a failed request.

## Technology

React 18, Chart.js 4, Vite, OpenWeatherMap API

## Prerequisites

Node.js 18 or later, with npm, and an [OpenWeatherMap API key](https://openweathermap.org/api)

## Getting started

1. Set `API_KEY` in `src/App.jsx` to your OpenWeatherMap API key.
2. Install and start:

   ```bash
   npm install
   npm run dev
   ```

## Project structure

| Path | Description |
|---|---|
| `src/App.jsx` | Forecast request and chart |
| `src/styles.css` | Styles |

## Context

Experiment 13 of the web technologies laboratory course.
