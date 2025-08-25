[index.html.html](https://github.com/user-attachments/files/21964061/index.html.html)
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="mobile-web-app-capable" content="yes">
    <title>Fear Messenger</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #1a1a2e;
            --secondary: #16213e;
            --accent: #e94560;
            --text: #f0f0f0;
            --text-secondary: #b8b8b8;
            --online: #00ff8c;
            --offline: #7f8c8d;
            --card-bg: #222831;
            --input-bg: #2d4059;
            --success: #00cc66;
            --warning: #ff9900;
            --error: #ff4d4d;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
            font-family: 'Inter', sans-serif;
        }

        body {
            background-color: var(--primary);
            color: var(--text);
            height: 100vh;
            overflow: hidden;
            position: relative;
        }

        /* Mobile app container */
        .app-container {
            width: 100%;
            height: 100%;
            max-width: 480px;
            margin: 0 auto;
            position: relative;
            display: flex;
            flex-direction: column;
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.5);
            overflow: hidden;
        }

        /* Header */
        .header {
            background-color: var(--secondary);
            padding: 15px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid var(--accent);
            position: relative;
            z-index: 10;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo-icon {
            width: 35px;
            height: 35px;
            background: var(--accent);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            transform: rotate(-15deg);
        }

        .logo-text {
            font-weight: 700;
            font-size: 22px;
            letter-spacing: 1px;
        }

        .header-actions {
            display: flex;
            gap: 15px;
        }

        .header-btn {
            background: none;
            border: none;
            color: var(--text);
            font-size: 18px;
            cursor: pointer;
        }

        /* Content area */
        .content {
            flex: 1;
            overflow-y: auto;
            padding: 10px;
            position: relative;
        }

        /* Profile Screen */
        .profile-screen {
            padding: 20px;
        }

        .profile-header {
            text-align: center;
            margin-bottom: 30px;
        }

        .profile-avatar {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--accent) 0%, var(--secondary) 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            font-weight: bold;
            margin: 0 auto 15px;
            color: white;
        }

        .profile-name {
            font-size: 24px;
            font-weight: 700;
            margin-bottom: 5px;
        }

        .profile-status {
            color: var(--online);
            font-size: 14px;
        }

        .profile-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-bottom: 30px;
        }

        .stat-item {
            background-color: var(--card-bg);
            padding: 15px;
            border-radius: 12px;
            text-align: center;
        }

        .stat-number {
            font-size: 24px;
            font-weight: 700;
            color: var(--accent);
            margin-bottom: 5px;
        }

        .stat-label {
            font-size: 12px;
            color: var(--text-secondary);
        }

        .profile-menu {
            background-color: var(--card-bg);
            border-radius: 15px;
            overflow: hidden;
        }

        .menu-item {
            display: flex;
            align-items: center;
            padding: 18px 20px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            cursor: pointer;
            transition: background-color 0.3s;
        }

        .menu-item:active {
            background-color: var(--secondary);
        }

        .menu-item:last-child {
            border-bottom: none;
        }

        .menu-icon {
            width: 24px;
            text-align: center;
            margin-right: 15px;
            color: var(--accent);
        }

        .menu-text {
            flex: 1;
            font-weight: 500;
        }

        .menu-arrow {
            color: var(--text-secondary);
        }

        /* Settings Screen */
        .settings-screen {
            padding: 20px;
        }

        .settings-group {
            background-color: var(--card-bg);
            border-radius: 15px;
            margin-bottom: 20px;
            overflow: hidden;
        }

        .settings-title {
            padding: 15px 20px;
            font-weight: 600;
            color: var(--accent);
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .setting-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 15px 20px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.1);
        }

        .setting-item:last-child {
            border-bottom: none;
        }

        .setting-info {
            flex: 1;
        }

        .setting-name {
            font-weight: 500;
            margin-bottom: 3px;
        }

        .setting-desc {
            font-size: 12px;
            color: var(--text-secondary);
        }

        .toggle-switch {
            position: relative;
            display: inline-block;
            width: 50px;
            height: 24px;
        }

        .toggle-switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }

        .slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: var(--input-bg);
            transition: .4s;
            border-radius: 24px;
        }

        .slider:before {
            position: absolute;
            content: "";
            height: 18px;
            width: 18px;
            left: 3px;
            bottom: 3px;
            background-color: white;
            transition: .4s;
            border-radius: 50%;
        }

        input:checked + .slider {
            background-color: var(--accent);
        }

        input:checked + .slider:before {
            transform: translateX(26px);
        }

        /* Chat list */
        .chats-list {
            padding: 10px 0;
        }

        .empty-state {
            text-align: center;
            padding: 60px 20px;
            color: var(--text-secondary);
        }

        .empty-icon {
            font-size: 50px;
            margin-bottom: 15px;
            color: var(--accent);
        }

        /* Bottom navigation */
        .bottom-nav {
            display: flex;
            justify-content: space-around;
            padding: 12px;
            background-color: var(--secondary);
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        .nav-btn {
            background: none;
            border: none;
            color: var(--text-secondary);
            font-size: 20px;
            cursor: pointer;
            position: relative;
            transition: color 0.3s;
            padding: 8px;
        }

        .nav-btn.active {
            color: var(--accent);
        }

        .nav-badge {
            position: absolute;
            top: 0;
            right: 0;
            background-color: var(--accent);
            color: white;
            font-size: 10px;
            width: 16px;
            height: 16px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Notification */
        .notification {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background-color: var(--accent);
            color: white;
            padding: 12px 20px;
            border-radius: 25px;
            z-index: 1000;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
            opacity: 0;
            transition: opacity 0.5s;
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Scrollbar */
        ::-webkit-scrollbar {
            width: 5px;
        }

        ::-webkit-scrollbar-track {
            background: transparent;
        }

        ::-webkit-scrollbar-thumb {
            background: var(--accent);
            border-radius: 10px;
        }
    </style>
</head>
<body>
    <div class="app-container">
        <!-- Main App -->
        <div id="main-app">
            <!-- Header -->
            <div class="header">
                <div class="logo">
                    <div class="logo-icon">🐻</div>
                    <div class="logo-text">Fear</div>
                </div>
                <div class="header-actions">
                    <button class="header-btn" id="search-btn"><i class="fas fa-search"></i></button>
                    <button class="header-btn" id="menu-btn"><i class="fas fa-ellipsis-v"></i></button>
                </div>
            </div>

            <!-- Content Area -->
            <div class="content">
                <!-- Profile Screen -->
                <div class="profile-screen" id="profile-screen" style="display: none;">
                    <div class="profile-header">
                        <div class="profile-avatar" id="profile-avatar">U</div>
                        <div class="profile-name" id="profile-name">Username</div>
                        <div class="profile-status" id="profile-status">online</div>
                    </div>

                    <div class="profile-stats">
                        <div class="stat-item">
                            <div class="stat-number" id="stat-chats">0</div>
                            <div class="stat-label">Чаты</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-number" id="stat-contacts">0</div>
                            <div class="stat-label">Контакты</div>
                        </div>
                        <div class="stat-item">
                            <div class="stat-number" id="stat-calls">0</div>
                            <div class="stat-label">Звонки</div>
                        </div>
                    </div>

                    <div class="profile-menu">
                        <div class="menu-item" id="edit-profile-btn">
                            <div class="menu-icon"><i class="fas fa-user-edit"></i></div>
                            <div class="menu-text">Редактировать профиль</div>
                            <div class="menu-arrow"><i class="fas fa-chevron-right"></i></div>
                        </div>
                        <div class="menu-item" id="privacy-btn">
                            <div class="menu-icon"><i class="fas fa-lock"></i></div>
                            <div class="menu-text">Приватность</div>
                            <div class="menu-arrow"><i class="fas fa-chevron-right"></i></div>
                        </div>
                        <div class="menu-item" id="security-btn">
                            <div class="menu-icon"><i class="fas fa-shield-alt"></i></div>
                            <div class="menu-text">Безопасность</div>
                            <div class="menu-arrow"><i class="fas fa-chevron-right"></i></div>
                        </div>
                    </div>
                </div>

                <!-- Settings Screen -->
                <div class="settings-screen" id="settings-screen" style="display: none;">
                    <div class="settings-group">
                        <div class="settings-title">Уведомления</div>
                        <div class="setting-item">
                            <div class="setting-info">
                                <div class="setting-name">Включить уведомления</div>
                                <div class="setting-desc">Получать уведомления о новых сообщениях</div>
                            </div>
                            <label class="toggle-switch">
                                <input type="checkbox" id="notifications-toggle" checked>
                                <span class="slider"></span>
                            </label>
                        </div>
                        <div class="setting-item">
                            <div class="setting-info">
                                <div class="setting-name">Звук уведомлений</div>
                                <div class="setting-desc">Воспроизводить звук при получении сообщений</div>
                            </div>
                            <label class="toggle-switch">
                                <input type="checkbox" id="sound-toggle" checked>
                                <span class="slider"></span>
                            </label>
                        </div>
                    </div>

                    <div class="settings-group">
                        <div class="settings-title">Внешний вид</div>
                        <div class="setting-item">
                            <div class="setting-info">
                                <div class="setting-name">Темная тема</div>
                                <div class="setting-desc">Использовать темный режим интерфейса</div>
                            </div>
                            <label class="toggle-switch">
                                <input type="checkbox" id="dark-mode-toggle" checked>
                                <span class="slider"></span>
                            </label>
                        </div>
                    </div>

                    <div class="settings-group">
                        <div class="settings-title">Конфиденциальность</div>
                        <div class="setting-item">
                            <div class="setting-info">
                                <div class="setting-name">Статус онлайн</div>
                                <div class="setting-desc">Показывать другим пользователям, что вы онлайн</div>
                            </div>
                            <label class="toggle-switch">
                                <input type="checkbox" id="online-status-toggle" checked>
                                <span class="slider"></span>
                            </label>
                        </div>
                        <div class="setting-item">
                            <div class="setting-info">
                                <div class="setting-name">Последний раз в сети</div>
                                <div class="setting-desc">Показывать время вашего последнего посещения</div>
                            </div>
                            <label class="toggle-switch">
                                <input type="checkbox" id="last-seen-toggle" checked>
                                <span class="slider"></span>
                            </label>
                        </div>
                    </div>

                    <div class="settings-group">
                        <div class="settings-title">Аккаунт</div>
                        <div class="menu-item" id="change-password-btn">
                            <div class="menu-icon"><i class="fas fa-key"></i></div>
                            <div class="menu-text">Сменить пароль</div>
                            <div class="menu-arrow"><i class="fas fa-chevron-right"></i></div>
                        </div>
                        <div class="menu-item" id="logout-btn">
                            <div class="menu-icon"><i class="fas fa-sign-out-alt"></i></div>
                            <div class="menu-text">Выйти</div>
                            <div class="menu-arrow"><i class="fas fa-chevron-right"></i></div>
                        </div>
                    </div>
                </div>

                <!-- Chats Tab -->
                <div class="chats-list" id="chats-tab">
                    <div class="empty-state">
                        <div class="empty-icon"><i class="fas fa-comments"></i></div>
                        <h3>Нет чатов</h3>
                        <p>Начните общение с другими пользователями</p>
                    </div>
                </div>
            </div>

            <!-- Bottom Navigation -->
            <div class="bottom-nav">
                <button class="nav-btn active" data-tab="chats"><i class="fas fa-comment-alt"></i></button>
                <button class="nav-btn" data-tab="contacts"><i class="fas fa-users"></i></button>
                <button class="nav-btn" id="profile-btn"><i class="fas fa-user"></i></button>
                <button class="nav-btn" id="settings-btn"><i class="fas fa-cog"></i></button>
            </div>
        </div>

        <!-- Notification -->
        <div class="notification" id="notification"></div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // DOM Elements
            const mainApp = document.getElementById('main-app');
            const notification = document.getElementById('notification');
            
            // Screens
            const profileScreen = document.getElementById('profile-screen');
            const settingsScreen = document.getElementById('settings-screen');
            const chatsTab = document.getElementById('chats-tab');
            
            // Profile elements
            const profileAvatar = document.getElementById('profile-avatar');
            const profileName = document.getElementById('profile-name');
            const profileStatus = document.getElementById('profile-status');
            const statChats = document.getElementById('stat-chats');
            const statContacts = document.getElementById('stat-contacts');
            const statCalls = document.getElementById('stat-calls');
            
            // Navigation buttons
            const profileBtn = document.getElementById('profile-btn');
            const settingsBtn = document.getElementById('settings-btn');
            const logoutBtn = document.getElementById('logout-btn');
            
            // Settings toggles
            const notificationsToggle = document.getElementById('notifications-toggle');
            const soundToggle = document.getElementById('sound-toggle');
            const darkModeToggle = document.getElementById('dark-mode-toggle');
            const onlineStatusToggle = document.getElementById('online-status-toggle');
            const lastSeenToggle = document.getElementById('last-seen-toggle');

            // App state
            let accounts = JSON.parse(localStorage.getItem('fear_accounts')) || {};
            let currentUser = null;
            let settings = JSON.parse(localStorage.getItem('fear_settings')) || {
                notifications: true,
                sound: true,
                darkMode: true,
                onlineStatus: true,
                lastSeen: true
            };

            // Initialize the app
            function initApp() {
                // Check if user is logged in
                const savedUser = localStorage.getItem('fear_currentUser');
                if (savedUser) {
                    currentUser = JSON.parse(savedUser);
                    loadUserProfile();
                    loadSettings();
                    showMainApp();
                } else {
                    // No user logged in, show login screen
                    window.location.reload();
                }
            }

            // Load user profile
            function loadUserProfile() {
                if (!currentUser) return;
                
                profileName.textContent = currentUser.username;
                profileAvatar.textContent = currentUser.username.charAt(0).toUpperCase();
                
                // Update stats
                statChats.textContent = currentUser.chats ? currentUser.chats.length : 0;
                statContacts.textContent = currentUser.contacts ? currentUser.contacts.length : 0;
                statCalls.textContent = currentUser.calls ? currentUser.calls.length : 0;
                
                // Update status
                profileStatus.textContent = settings.onlineStatus ? 'online' : 'offline';
                profileStatus.style.color = settings.onlineStatus ? 'var(--online)' : 'var(--offline)';
            }

            // Load settings
            function loadSettings() {
                notificationsToggle.checked = settings.notifications;
                soundToggle.checked = settings.sound;
                darkModeToggle.checked = settings.darkMode;
                onlineStatusToggle.checked = settings.onlineStatus;
                lastSeenToggle.checked = settings.lastSeen;
            }

            // Save settings
            function saveSettings() {
                localStorage.setItem('fear_settings', JSON.stringify(settings));
            }

            // Show main app
            function showMainApp() {
                mainApp.style.display = 'block';
            }

            // Show notification
            function showNotification(message, type = 'info') {
                notification.textContent = message;
                notification.style.backgroundColor = type === 'error' ? 'var(--error)' : 
                                                  type === 'success' ? 'var(--success)' : 'var(--accent)';
                notification.style.opacity = '1';
                
                setTimeout(() => {
                    notification.style.opacity = '0';
                }, 3000);
            }

            // Setup event listeners
            function setupEventListeners() {
                // Profile button
                profileBtn.addEventListener('click', () => {
                    chatsTab.style.display = 'none';
                    settingsScreen.style.display = 'none';
                    profileScreen.style.display = 'block';
                    
                    // Update active nav button
                    document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.remove('active'));
                    profileBtn.classList.add('active');
                });

                // Settings button
                settingsBtn.addEventListener('click', () => {
                    chatsTab.style.display = 'none';
                    profileScreen.style.display = 'none';
                    settingsScreen.style.display = 'block';
                    
                    // Update active nav button
                    document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.remove('active'));
                    settingsBtn.classList.add('active');
                });

                // Chats button
                document.querySelector('[data-tab="chats"]').addEventListener('click', () => {
                    profileScreen.style.display = 'none';
                    settingsScreen.style.display = 'none';
                    chatsTab.style.display = 'block';
                    
                    // Update active nav button
                    document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.remove('active'));
                    document.querySelector('[data-tab="chats"]').classList.add('active');
                });

                // Settings toggles
                notificationsToggle.addEventListener('change', () => {
                    settings.notifications = notificationsToggle.checked;
                    saveSettings();
                    showNotification(notificationsToggle.checked ? 'Уведомления включены' : 'Уведомления выключены');
                });

                soundToggle.addEventListener('change', () => {
                    settings.sound = soundToggle.checked;
                    saveSettings();
                    showNotification(soundToggle.checked ? 'Звук включен' : 'Звук выключен');
                });

                darkModeToggle.addEventListener('change', () => {
                    settings.darkMode = darkModeToggle.checked;
                    saveSettings();
                    showNotification(darkModeToggle.checked ? 'Темная тема включена' : 'Темная тема выключена');
                });

                onlineStatusToggle.addEventListener('change', () => {
                    settings.onlineStatus = onlineStatusToggle.checked;
                    saveSettings();
                    profileStatus.textContent = settings.onlineStatus ? 'online' : 'offline';
                    profileStatus.style.color = settings.onlineStatus ? 'var(--online)' : 'var(--offline)';
                    showNotification(onlineStatusToggle.checked ? 'Статус онлайн виден' : 'Статус онлайн скрыт');
                });

                lastSeenToggle.addEventListener('change', () => {
                    settings.lastSeen = lastSeenToggle.checked;
                    saveSettings();
                    showNotification(lastSeenToggle.checked ? 'Время последнего посещения видно' : 'Время последнего посещения скрыто');
                });

                // Logout button
                logoutBtn.addEventListener('click', () => {
                    if (confirm('Вы уверены, что хотите выйти?')) {
                        localStorage.removeItem('fear_currentUser');
                        window.location.reload();
                    }
                });

                // Edit profile button
                document.getElementById('edit-profile-btn').addEventListener('click', () => {
                    showNotification('Редактирование профиля будет доступно в следующем обновлении');
                });

                // Privacy button
                document.getElementById('privacy-btn').addEventListener('click', () => {
                    showNotification('Настройки приватности будут доступны в следующем обновлении');
                });

                // Security button
                document.getElementById('security-btn').addEventListener('click', () => {
                    showNotification('Настройки безопасности будут доступны в следующем обновлении');
                });

                // Change password button
                document.getElementById('change-password-btn').addEventListener('click', () => {
                    showNotification('Смена пароля будет доступна в следующем обновлении');
                });
            }

            // Initialize the app
            initApp();
            setupEventListeners();

            // Create demo accounts if none exist
            if (Object.keys(accounts).length === 0) {
                accounts['user1'] = { 
                    username: 'user1',
                    password: 'password1',
                    chats: [],
                    calls: [],
                    contacts: []
                };
                
                accounts['user2'] = { 
                    username: 'user2',
                    password: 'password2',
                    chats: [],
                    calls: [],
                    contacts: []
                };
                
                localStorage.setItem('fear_accounts', JSON.stringify(accounts));
            }
        });
    </script>
</body>
</html>
