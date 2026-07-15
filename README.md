# Gym Management System — Frontend (React)

## Stack
- React 18, React Router 6, Axios

## 1. Install dependencies

```bash
cd gym-frontend
npm install
```

## 2. Point at your backend
The API base URL is set in `src/api/axiosClient.js`:

```js
baseURL: 'http://localhost:8080/api'
```

Update it if your backend runs elsewhere.

## 3. Run

```bash
npm start
```

Opens at **http://localhost:3000**.

## Structure

```
src/
  api/            axios instance + grouped API calls
  context/         AuthContext (login/register/logout, JWT stored in localStorage)
  components/      Layout (sidebar nav), ProtectedRoute, StatusBadge
  pages/
    Login.js, Register.js
    member/        Dashboard, MembershipRenewal, WorkoutPlanView, Attendance
    trainer/       Dashboard, AssignWorkout, TrackProgress
    admin/         Dashboard, MembershipManagement, FeeReports, TrainerManagement
```

## How auth works
On login/register, the backend returns a JWT + role. The token is stored in
`localStorage` and attached to every request via an Axios interceptor. Routes
are gated client-side by `ProtectedRoute` (redirects to `/login` if not
authenticated, or to the user's own dashboard if their role doesn't match).

## Notes
- The sidebar navigation and available pages change based on the logged-in
  user's role (Member / Trainer / Admin).
- Styling is a small custom design system in `src/index.css` (CSS variables +
  utility classes) — no UI framework dependency.
