
// SAMM Metaverse Website JavaScript

// Show welcome message
window.addEventListener("load", function () {
    console.log("Welcome to SAMM Metaverse!");
});

// Smooth navigation
document.querySelectorAll('nav a').forEach(function (link) {
    link.addEventListener("click", function (event) {
        const target = document.querySelector(this.getAttribute("href"));

        if (target) {
            event.preventDefault();
            target.scrollIntoView({
                behavior: "smooth"
            });
        }
    });
});

// Experience card interaction
document.querySelectorAll(".card").forEach(function (card) {
    card.addEventListener("click", function () {
        const title = this.querySelector("h3");

        if (title) {
            alert("Welcome to " + title.textContent + "!");
        }
    });
});

// Contact form
const contactForm = document.querySelector("form");

if (contactForm) {
    contactForm.addEventListener("submit", function (event) {
        event.preventDefault();

        const name = document.querySelector('input[type="text"]').value;
        const email = document.querySelector('input[type="email"]').value;
        const message = document.querySelector("textarea").value;

        if (!name || !email || !message) {
            alert("Please fill in all fields.");
            return;
        }

        const subject = encodeURIComponent("SAMM Metaverse Website Enquiry");
        const body = encodeURIComponent(
            "Name: " + name +
            "\nEmail: " + email +
            "\nMessage: " + message
        );

        window.location.href =
            "mailto:contact@samm.org.in?subject=" +
            subject + "&body=" + body;

        alert("Your email application will open to send your message.");
        contactForm.reset();
    });
}

// Back to top button support
window.addEventListener("scroll", function () {
    console.log("SAMM Metaverse website is active.");
});
