<!DOCTYPE html><html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CHST Minna Student Complaint Portal</title><style>
* { box-sizing: border-box; }

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #F7F0E6;
    color: #493326;
}

header {
    background: #4B2675;
    color: white;
    padding: 20px;
    text-align: center;
}

header h2 { margin: 5px 0; }

.container {
    width: 92%;
    max-width: 600px;
    margin: 25px auto;
    background: #FFFAF2;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 3px 12px #0002;
}

h3 { color: #4B2675; }

input, select, textarea {
    width: 100%;
    padding: 12px;
    margin: 8px 0 15px;
    border: 1px solid #c9b9a8;
    border-radius: 7px;
    font-size: 15px;
}

textarea {
    min-height: 110px;
    resize: vertical;
}

button {
    width: 100%;
    padding: 13px;
    background: #4B2675;
    color: white;
    border: none;
    border-radius: 7px;
    font-size: 16px;
    cursor: pointer;
    margin: 5px 0;
}

button:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

button:hover { background: #79502F; }

.secondary { background: #79502F; }
.danger { background: #a32929; }

.hidden { display: none !important; }

.message {
    padding: 10px;
    margin: 10px 0;
    border-radius: 6px;
    background: #eee3f7;
    overflow-wrap: anywhere;
}

.card {
    background: white;
    border: 1px solid #ddd;
    border-left: 5px solid #4B2675;
    border-radius: 8px;
    padding: 15px;
    margin: 15px 0;
    overflow-wrap: anywhere;
}

.card p { line-height: 1.5; }

.status {
    font-weight: bold;
    color: #79502F;
}

footer {
    text-align: center;
    padding: 20px;
    font-size: 13px;
    color: #79502F;
}
</style></head><body><header>
    <h2>CHST MINNA</h2>
    <p>STUDENT COMPLAINT PORTAL</p>
</header><!-- LOGIN PAGE --><div class="container" id="loginPage"><h3>Student / Admin Login</h3>

<div id="loginMessage" class="message hidden"></div>

<label>Matric Number or Admin Email</label>
<input type="text" id="loginIdentity"
placeholder="Enter matric number or admin email">

<label>Password</label>
<input type="password" id="loginPassword"
placeholder="Enter your password">

<button id="loginButton">Login</button>

<p>Don't have a student account?</p>

<button class="secondary" id="showRegister">
    Register as a Student
</button>

</div><!-- REGISTRATION PAGE --><div class="container hidden" id="registerPage"><h3>Student Registration</h3>

<div id="registerMessage" class="message hidden"></div>

<label>Full Name</label>
<input type="text" id="regName" placeholder="Enter full name">

<label>Matric Number</label>
<input type="text" id="regMatric" placeholder="Enter matric number">

<label>Department</label>
<input type="text" id="regDepartment" placeholder="Enter department">

<label>Password</label>
<input type="password" id="regPassword" placeholder="Create a password">

<button id="registerButton">Create Account</button>

<button class="secondary" id="showLogin">
    Back to Login
</button>

</div><!-- STUDENT DASHBOARD --><div class="container hidden" id="studentDashboard"><h3>Student Dashboard</h3>

<div id="studentWelcome" class="message"></div>

<h3>Submit a Complaint</h3>

<div id="complaintMessage" class="message hidden"></div>

<label>Complaint Title</label>
<input type="text" id="complaintTitle"
placeholder="Enter complaint title">

<label>Complaint Category</label>

<select id="complaintCategory">
    <option value="">Select category</option>
    <option>Academic Issues</option>
    <option>School Fees</option>
    <option>Lecturers</option>
    <option>Departmental Issues</option>
    <option>Hostel Issues</option>
    <option>Welfare</option>
    <option>Other</option>
</select>

<label>Describe Your Complaint</label>
<textarea id="complaintDescription"
placeholder="Explain your complaint here"></textarea>

<button id="submitComplaint">Submit Complaint</button>

<hr>

<!-- TRACKING -->

<h3>Track a Complaint</h3>

<div id="trackingMessage" class="message hidden"></div>

<label>Complaint Reference Number</label>

<input type="text" id="trackingNumber"
placeholder="Example: CHST-XXXXXXXX">

<button id="trackComplaint">Track Complaint</button>

<div id="trackingResult"></div>

<hr>

<h3>My Complaints</h3>

<div id="myComplaints"></div>

<button class="danger" id="studentLogout">
    Logout
</button>

</div><!-- ADMIN DASHBOARD --><div class="container hidden" id="adminDashboard"><h3>Administrator Dashboard</h3>

<div class="message">
    Welcome, Administrator.
</div>

<p>
    Total complaints:
    <strong id="totalComplaints">0</strong>
</p>

<button class="secondary" id="refreshComplaints">
    Refresh Complaints
</button>

<div id="adminMessage" class="message hidden"></div>

<div id="allComplaints"></div>

<button class="danger" id="adminLogout">
    Logout
</button>

</div><footer>
    CHST Minna Student Complaint Portal
</footer><script type="module">

/* FIREBASE IMPORTS */

import { initializeApp }
from "https://www.gstatic.com/firebasejs/12.6.0/firebase-app.js";

import {
    getAuth,
    createUserWithEmailAndPassword,
    signInWithEmailAndPassword,
    signOut,
    onAuthStateChanged
} from "https://www.gstatic.com/firebasejs/12.6.0/firebase-auth.js";

import {
    getFirestore,
    doc,
    setDoc,
    getDoc,
    addDoc,
    collection,
    getDocs,
    query,
    where,
    updateDoc,
    deleteDoc,
    serverTimestamp
} from "https://www.gstatic.com/firebasejs/12.6.0/firebase-firestore.js";


/* FIREBASE CONFIGURATION */

const firebaseConfig = {

    apiKey: "AIzaSyDHnN3JGJ6ZtsxeTBL8DSznfj5B8suPezU",

    authDomain: "chst-minna-student-portal.firebaseapp.com",

    projectId: "chst-minna-student-portal",

    storageBucket: "chst-minna-student-portal.firebasestorage.app",

    messagingSenderId: "428183336092",

    appId: "1:428183336092:web:38d124b4a7707e64d7a959",

    measurementId: "G-6L7GW8YCWQ"

};


/* ADMIN UID */

const ADMIN_UID = "1pzWxDCvzGSGGgR6jKuonFT9ajD3";


/* INITIALIZE FIREBASE */

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);


/* CURRENT USER */

let currentUser = null;
let currentStudent = null;
let currentIsAdmin = false;
let registrationInProgress = false;


/* PAGE CONTROL */

const pages = [
    "loginPage",
    "registerPage",
    "studentDashboard",
    "adminDashboard"
];

function showPage(pageId) {

    pages.forEach(id => {
        document.getElementById(id).classList.add("hidden");
    });

    document.getElementById(pageId).classList.remove("hidden");

}


/* MESSAGE DISPLAY */

function showMessage(id, message) {

    const box = document.getElementById(id);

    box.textContent = message;

    box.classList.remove("hidden");

}

function hideMessage(id) {

    document.getElementById(id).classList.add("hidden");

}


/* HTML PROTECTION */

function escapeHTML(value) {

    return String(value ?? "").replace(
        /[&<>"']/g,
        character => ({
            "&": "&amp;",
            "<": "&lt;",
            ">": "&gt;",
            '"': "&quot;",
            "'": "&#039;"
        })[character]
    );

}


/* MATRIC NUMBER TO EMAIL */

function matricToEmail(matric) {

    return matric.trim().toLowerCase() +
    "@chstminna-portal.com";

}


/* SHOW REGISTRATION */

document.getElementById("showRegister")
.addEventListener("click", () => {

    hideMessage("registerMessage");
    showPage("registerPage");

});


/* BACK TO LOGIN */

document.getElementById("showLogin")
.addEventListener("click", () => {

    hideMessage("loginMessage");
    showPage("loginPage");

});


/* ADMIN VERIFICATION */

async function checkAdmin(uid, userEmail) {

    if (uid !== ADMIN_UID) {

        return {
            exists: false,
            valid: false
        };

    }

    const adminRef = doc(db, "admins", ADMIN_UID);

    const adminSnap = await getDoc(adminRef);

    if (!adminSnap.exists()) {
        throw new Error("Admin document not found in Firestore.");
    }

    const adminData = adminSnap.data();

    if (adminData.approved !== true) {
        throw new Error("Administrator approval is not true.");
    }

    if (
        String(adminData.role || "").trim().toLowerCase()
        !== "admin"
    ) {
        throw new Error("Administrator role is incorrect.");
    }

    if (
        adminData.email &&
        String(adminData.email).trim().toLowerCase()
        !== String(userEmail || "").trim().toLowerCase()
    ) {
        throw new Error("Administrator email does not match.");
    }

    return {
        exists: true,
        valid: true
    };

}


/* OPEN CORRECT DASHBOARD */

async function openUserDashboard(user) {

    currentUser = user;
    currentStudent = null;
    currentIsAdmin = false;

    try {

        const adminResult = await checkAdmin(
            user.uid,
            user.email
        );

        if (adminResult.exists && adminResult.valid) {

            currentIsAdmin = true;

            showPage("adminDashboard");

            await loadAllComplaints();

            return;

        }

        const studentRef = doc(db, "students", user.uid);

        const studentSnap = await getDoc(studentRef);

        if (!studentSnap.exists()) {

            await signOut(auth);

            showMessage(
                "loginMessage",
                "Account not found. Your student profile does not exist."
            );

            return;

        }

        currentStudent = studentSnap.data();

        document.getElementById("studentWelcome").textContent =
            "Welcome, " + currentStudent.name +
            " | " + currentStudent.matric;

        showPage("studentDashboard");

        await loadMyComplaints();

    } catch (error) {

        console.error("Dashboard error:", error);

        showMessage(
            "loginMessage",
            "Unable to load account: " + error.message
        );

    }

}


/* STUDENT REGISTRATION */

document.getElementById("registerButton")
.addEventListener("click", async () => {

    const button = document.getElementById("registerButton");

    const name = document.getElementById("regName").value.trim();
    const matric = document.getElementById("regMatric").value.trim();
    const department = document.getElementById("regDepartment").value.trim();
    const password = document.getElementById("regPassword").value;

    hideMessage("registerMessage");

    if (!name || !matric || !department || !password) {

        showMessage("registerMessage", "Please complete all fields.");
        return;

    }

    if (password.length < 6) {

        showMessage(
            "registerMessage",
            "Password must contain at least 6 characters."
        );

        return;

    }

    button.disabled = true;
    button.textContent = "Creating Account...";

    registrationInProgress = true;

    try {

        const email = matricToEmail(matric);

        const result = await createUserWithEmailAndPassword(
            auth,
            email,
            password
        );

        await setDoc(
            doc(db, "students", result.user.uid),
            {
                name: name,
                matric: matric,
                department: department,
                createdAt: serverTimestamp()
            }
        );

        registrationInProgress = false;

        alert("Registration successful.");

        document.getElementById("regName").value = "";
        document.getElementById("regMatric").value = "";
        document.getElementById("regDepartment").value = "";
        document.getElementById("regPassword").value = "";

        await openUserDashboard(result.user);

    } catch (error) {

        registrationInProgress = false;

        console.error("Registration error:", error);

        showMessage(
            "registerMessage",
            "Registration failed: " + error.message
        );

    } finally {

        button.disabled = false;
        button.textContent = "Create Account";

    }

});


/* LOGIN */

document.getElementById("loginButton")
.addEventListener("click", async () => {

    const button = document.getElementById("loginButton");

    const identity = document.getElementById("loginIdentity").value.trim();
    const password = document.getElementById("loginPassword").value;

    hideMessage("loginMessage");

    if (!identity || !password) {

        showMessage("loginMessage", "Enter your login details.");
        return;

    }

    button.disabled = true;
    button.textContent = "Logging in...";

    try {

        const email = identity.includes("@")
            ? identity.trim().toLowerCase()
            : matricToEmail(identity);

        await signInWithEmailAndPassword(
            auth,
            email,
            password
        );

    } catch (error) {

        console.error("Login error:", error);

        showMessage(
            "loginMessage",
            "Login failed: " + error.message
        );

    } finally {

        button.disabled = false;
        button.textContent = "Login";

    }

});


/* AUTHENTICATION STATE */

onAuthStateChanged(auth, async (user) => {

    if (registrationInProgress) return;

    if (!user) {

        currentUser = null;
        currentStudent = null;
        currentIsAdmin = false;

        showPage("loginPage");

        return;

    }

    await openUserDashboard(user);

});


/* SUBMIT COMPLAINT WITH REFERENCE NUMBER */

document.getElementById("submitComplaint")
.addEventListener("click", async () => {

    if (!currentUser || !currentStudent) {

        showMessage("complaintMessage", "Please log in again.");
        return;

    }

    const button = document.getElementById("submitComplaint");

    const title = document.getElementById("complaintTitle").value.trim();
    const category = document.getElementById("complaintCategory").value;
    const description = document.getElementById("complaintDescription").value.trim();

    hideMessage("complaintMessage");

    if (!title || !category || !description) {

        showMessage(
            "complaintMessage",
            "Please complete all complaint fields."
        );

        return;

    }

    button.disabled = true;
    button.textContent = "Submitting...";

    try {

        const complaintRef = doc(collection(db, "complaints"));

        const referenceNumber = "CHST-" + complaintRef.id;

        await setDoc(complaintRef, {

            uid: currentUser.uid,

            name: currentStudent.name,

            matric: currentStudent.matric,

            department: currentStudent.department,

            title: title,

            category: category,

            description: description,

            referenceNumber: referenceNumber,

            status: "Pending",

            response: "",

            createdAt: serverTimestamp()

        });

        document.getElementById("complaintTitle").value = "";
        document.getElementById("complaintCategory").value = "";
        document.getElementById("complaintDescription").value = "";

        showMessage(
            "complaintMessage",
            "Complaint submitted successfully! Reference Number: " + referenceNumber
        );

        await loadMyComplaints();

    } catch (error) {

        console.error("Complaint submission error:", error);

        showMessage(
            "complaintMessage",
            "Submission failed: " + error.message
        );

    } finally {

        button.disabled = false;
        button.textContent = "Submit Complaint";

    }

});


/* LOAD STUDENT COMPLAINTS */

async function loadMyComplaints() {

    if (!currentUser) return;

    const box = document.getElementById("myComplaints");

    box.innerHTML = "Loading complaints...";

    try {

        const q = query(
            collection(db, "complaints"),
            where("uid", "==", currentUser.uid)
        );

        const snapshot = await getDocs(q);

        if (snapshot.empty) {

            box.innerHTML =
                "<p>You have not submitted any complaints yet.</p>";

            return;

        }

        const complaints = [];

        snapshot.forEach(item => {

            complaints.push({
                id: item.id,
                ...item.data()
            });

        });

        complaints.sort((a, b) =>
            (b.createdAt?.seconds || 0) -
            (a.createdAt?.seconds || 0)
        );

        box.innerHTML = "";

        complaints.forEach(item => {

            const card = document.createElement("div");

            card.className = "card";

            card.innerHTML = `

                <h3>${escapeHTML(item.title)}</h3>

                <p>
                    <strong>Reference Number:</strong>
                    ${escapeHTML(item.referenceNumber || "Not available")}
                </p>

                <p>
                    <strong>Category:</strong>
                    ${escapeHTML(item.category)}
                </p>

                <p>${escapeHTML(item.description)}</p>

                <p class="status">
                    Status: ${escapeHTML(item.status)}
                </p>

                <p>
                    <strong>Admin Response:</strong>
                    ${escapeHTML(item.response || "No response yet.")}
                </p>

            `;

            box.appendChild(card);

        });

    } catch (error) {

        console.error("Student complaints error:", error);

        box.textContent =
            "Could not load complaints: " + error.message;

    }

}


/* TRACK COMPLAINT */

document.getElementById("trackComplaint")
.addEventListener("click", async () => {

    hideMessage("trackingMessage");

    const reference = document.getElementById("trackingNumber")
        .value.trim();

    const resultBox = document.getElementById("trackingResult");

    if (!currentUser) {

        showMessage("trackingMessage", "Please log in again.");
        return;

    }

    if (!reference.startsWith("CHST-") || reference.length <= 5) {

        showMessage(
            "trackingMessage",
            "Enter a valid complaint reference number."
        );

        return;

    }

    resultBox.textContent = "Checking complaint...";

    try {

        const complaintId = reference.substring(5);

        const complaintRef = doc(
            db,
            "complaints",
            complaintId
        );

        const complaintSnap = await getDoc(complaintRef);

        if (!complaintSnap.exists()) {

            resultBox.innerHTML = "";

            showMessage(
                "trackingMessage",
                "Complaint reference number not found."
            );

            return;

        }

        const complaint = complaintSnap.data();

        if (complaint.uid !== currentUser.uid) {

            resultBox.innerHTML = "";

            showMessage(
                "trackingMessage",
                "You are not authorised to view this complaint."
            );

            return;

        }

        resultBox.innerHTML = `

            <div class="card">

                <h3>Complaint Tracking Result</h3>

                <p>
                    <strong>Reference:</strong>
                    ${escapeHTML(complaint.referenceNumber)}
                </p>

                <p>
                    <strong>Title:</strong>
                    ${escapeHTML(complaint.title)}
                </p>

                <p>
                    <strong>Category:</strong>
                    ${escapeHTML(complaint.category)}
                </p>

                <p>
                    <strong>Status:</strong>
                    <span class="status">
                    ${escapeHTML(complaint.status)}
                    </span>
                </p>

                <p>
                    <strong>Administrator Response:</strong>
                    ${escapeHTML(
                        complaint.response || "Awaiting administrator response."
                    )}
                </p>

            </div>

        `;

    } catch (error) {

        console.error("Tracking error:", error);

        resultBox.innerHTML = "";

        showMessage(
            "trackingMessage",
            "Tracking failed: " + error.message
        );

    }

});


/* LOAD ADMIN COMPLAINTS */

async function loadAllComplaints() {

    if (!currentUser || !currentIsAdmin) return;

    const box = document.getElementById("allComplaints");

    box.innerHTML = "Loading complaints...";

    try {

        const snapshot = await getDocs(
            collection(db, "complaints")
        );

        document.getElementById("totalComplaints").textContent =
            snapshot.size;

        if (snapshot.empty) {

            box.innerHTML =
                "<p>No complaints have been submitted yet.</p>";

            return;

        }

        const complaints = [];

        snapshot.forEach(item => {

            complaints.push({
                id: item.id,
                ...item.data()
            });

        });

        complaints.sort((a, b) =>
            (b.createdAt?.seconds || 0) -
            (a.createdAt?.seconds || 0)
        );

        box.innerHTML = "";

        complaints.forEach(item => {

            const card = document.createElement("div");

            card.className = "card";

            card.innerHTML = `

                <h3>${escapeHTML(item.title)}</h3>

                <p>
                    <strong>Reference Number:</strong>
                    ${escapeHTML(item.referenceNumber || "Not available")}
                </p>

                <p>
                    <strong>Student:</strong>
                    ${escapeHTML(item.name)}
                </p>

                <p>
                    <strong>Matric Number:</strong>
                    ${escapeHTML(item.matric)}
                </p>

                <p>
                    <strong>Department:</strong>
                    ${escapeHTML(item.department)}
                </p>

                <p>
                    <strong>Category:</strong>
                    ${escapeHTML(item.category)}
                </p>

                <p>
                    <strong>Complaint:</strong>
                    ${escapeHTML(item.description)}
                </p>

                <label>Complaint Status</label>

                <select class="statusInput">

                    <option value="Pending"
                    ${item.status === "Pending" ? "selected" : ""}>
                    Pending
                    </option>

                    <option value="Under Review"
                    ${item.status === "Under Review" ? "selected" : ""}>
                    Under Review
                    </option>

                    <option value="Resolved"
                    ${item.status === "Resolved" ? "selected" : ""}>
                    Resolved
                    </option>

                </select>

                <label>Admin Response</label>

                <textarea class="responseInput">${escapeHTML(
                    item.response || ""
                )}</textarea>            <button class="saveButton">
                Save Response
            </button>

            <button class="danger deleteButton">
                Delete Complaint
            </button>

        `;


        /* SAVE RESPONSE */

        card.querySelector(".saveButton")
        .addEventListener("click", async () => {

            if (!currentIsAdmin) return;

            const saveButton = card.querySelector(".saveButton");

            const status = card.querySelector(".statusInput").value;

            const response = card.querySelector(".responseInput")
                .value.trim();

            saveButton.disabled = true;

            try {

                await updateDoc(
                    doc(db, "complaints", item.id),
                    {
                        status: status,
                        response: response
                    }
                );

                showMessage(
                    "adminMessage",
                    "Response saved successfully."
                );

            } catch (error) {

                console.error(error);

                showMessage(
                    "adminMessage",
                    "Update failed: " + error.message
                );

            } finally {

                saveButton.disabled = false;

            }

        });


        /* DELETE COMPLAINT */

        card.querySelector(".deleteButton")
        .addEventListener("click", async () => {

            if (!currentIsAdmin) return;

            if (!confirm(
                "Are you sure you want to delete this complaint?"
            )) return;

            const deleteButton = card.querySelector(".deleteButton");

            deleteButton.disabled = true;

            try {

                await deleteDoc(
                    doc(db, "complaints", item.id)
                );

                showMessage(
                    "adminMessage",
                    "Complaint deleted successfully."
                );

                await loadAllComplaints();

            } catch (error) {

                console.error(error);

                showMessage(
                    "adminMessage",
                    "Delete failed: " + error.message
                );

                deleteButton.disabled = false;

            }

        });

        box.appendChild(card);

    });

} catch (error) {

    console.error("Admin complaints error:", error);

    box.textContent =
        "Could not load complaints: " + error.message;

}

}

/* REFRESH ADMIN COMPLAINTS */

document.getElementById("refreshComplaints")
.addEventListener("click", async () => {

hideMessage("adminMessage");

await loadAllComplaints();

});

/* LOGOUT */

document.getElementById("studentLogout")
.addEventListener("click", async () => {

await signOut(auth);

});

document.getElementById("adminLogout")
.addEventListener("click", async () => {

await signOut(auth);

});

</script></body>
</html>
