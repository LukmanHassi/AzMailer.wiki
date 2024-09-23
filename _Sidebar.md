<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css">
    <title>Collapsible GitHub Sidebar</title>
</head>
<body>
    <div class="sidebar">
        <div class="menu-item">
            <h2 onclick="toggleMenu('repos')">Repositories</h2>
            <ul id="repos" class="submenu">
                <li><a href="#repo1">Repository 1</a></li>
                <li><a href="#repo2">Repository 2</a></li>
                <li><a href="#repo3">Repository 3</a></li>
            </ul>
        </div>
        <div class="menu-item">
            <h2 onclick="toggleMenu('settings')">Settings</h2>
            <ul id="settings" class="submenu">
                <li><a href="#profile">Profile</a></li>
                <li><a href="#billing">Billing</a></li>
                <li><a href="#security">Security</a></li>
            </ul>
        </div>
        <div class="menu-item">
            <h2 onclick="toggleMenu('more')">More</h2>
            <ul id="more" class="submenu">
                <li><a href="#help">Help</a></li>
                <li><a href="#feedback">Feedback</a></li>
            </ul>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>
