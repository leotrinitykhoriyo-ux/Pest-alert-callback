const express = require("express");
const app = express();

app.use(express.urlencoded({ extended: true }));
app.use(express.json());

app.post("/callback", (req, res) => {
    console.log("Incoming Data:", req.body);

    // Example USSD Response
    let response = "CON Welcome to your Agriculture Pest Alert System\n";
    response += "1. Report pest\n";
    response += "2. Receive alerts\n";

    res.send(response);
});

app.get("/", (req, res) => {
    res.send("Callback URL is working!");
});

const port = process.env.PORT || 3000;
app.listen(port, () => console.log("Server running on port", port));
