# 🍽️ Eat n Split App

A simple React application to manage shared expenses with friends. You can add friends, select them, and split bills easily while keeping track of who owes whom.

---

## 🚀 Live Demo

👉 https://travel-list-reactjs-w-j.netlify.app/

---

## 🚀 Features

- 👥 Add new friends with profile image
- 📋 View friend list with balances
- ✅ Select a friend to split bill
- 💸 Split expenses between you and your friend
- 📊 Real-time balance calculation
- 🔁 Toggle friend selection
- ❌ Close/Reset selection

---

## 🧠 How It Works

- Each friend has a **balance**
  - **Negative (-)** → You owe your friend
  - **Positive (+)** → Your friend owes you
  - **0** → You are even

- When splitting a bill:
  - If **you paid**, your friend owes you
  - If **friend paid**, you owe your friend

---

## 🛠️ Tech Stack

- React.js (useState)
- JavaScript (ES6+)
- CSS (for styling)

---

## 📸 Screenshots

![App Screenshot](./public/project-screenshot.png)

---

## ⚙️ Installation & Setup

```bash
# Clone the repository
git clone https://github.com/your-username/eat-n-split-app.git

# Navigate to project folder
cd eat-n-split-app

# Install dependencies
npm install

# Start development server
npm start
```

---

## 🧩 Key Concepts Practiced

- State management using `useState`
- Controlled components
- Conditional rendering
- Component composition
- Lifting state up
- Immutable state updates

---

## 📌 Example Logic

```js
function handleSplitBill(value) {
  setFriends((friends) =>
    friends.map((friend) =>
      friend.id === selectedFriend.id
        ? { ...friend, balance: friend.balance + value }
        : friend,
    ),
  );

  setSelectedFriend(null);
}
```

---

## 🧪 Future Improvements

- 🔍 Search friends
- 💾 Persist data using localStorage
- 📱 Responsive UI
- 🧾 Transaction history
- 🔐 Authentication system

---

## 🙌 Credits

This project is learning purpose only. It's not real project.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**Md Rana**  
Frontend Engineer (JavaScript / Reactjs / Next.js)

- 🔗 LinkedIn: [Connect with me](https://www.linkedin.com/in/iamtheasad/)

---

⭐ If you like this project, don't forget to give it a star!
