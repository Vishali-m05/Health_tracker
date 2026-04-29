# Health Challenge Tracker

A modern Angular application for tracking workout activities and progress. Built with Angular 14+, Angular Material, and Chart.js.



## Screenshot
![alt text](image.png) <!-- You can add a screenshot of your app here -->
![alt text](image-1.png)
![alt text](image-2.png)


## 🚀 Setup & Installation

Follow these steps to run the project locally:

### 1️⃣ Install Dependencies

```bash
npm install
```

### 2️⃣ Install Required Packages

```bash
npm install bootstrap
npm install chart.js@4.4.0 ng2-charts@5.0.4
```

### 3️⃣ Install Angular CLI (if not installed)

```bash
npm install -g @angular/cli@17
```

### 4️⃣ Run the Application

```bash
ng serve
```

Open your browser and navigate to:

```
http://localhost:4200/
```

---

## 🛠️ Environment Details

```bash
node -v   # v20.20.2
npm -v    # 10.8.2
```

✔️ Node: v20.20.2
✔️ npm: 10.8.2

---

## 📦 Tech Stack

* Angular 17
* Bootstrap
* Chart.js
* ng2-charts


## Features

- Add workouts with user name, type, and duration
- Support for custom workout types
- View workouts in a paginated table
- Search users by name
- Filter workouts by type
- Visual workout progress with interactive charts
- Responsive design using Tailwind CSS
- Data persistence using localStorage


## Technologies Used

- Angular 14+
- Angular Material
- Tailwind CSS
- Chart.js
- RxJS
- TypeScript

## Project Structure

```
src/
├── app/
│   ├── components/
│   │   ├── workout-form/
│   │   ├── workout-list/
│   │   └── workout-chart/
│   ├── services/
│   │   └── workout.service.ts
│   └── interfaces/
│       └── workout.interface.ts
├── assets/
└── styles.scss
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request


## Acknowledgments

- Angular Team for the amazing framework
- Chart.js for beautiful charts
- Tailwind CSS for the utility-first CSS framework
