<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Secure Vault - Password Manager</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-primary: #000000;
            --bg-secondary: #1c1c1e;
            --bg-tertiary: #2c2c2e;
            --bg-card: #1c1c1e;
            --text-primary: #ffffff;
            --text-secondary: #98989d;
            --text-tertiary: #636366;
            --accent: #007AFF;
            --accent-light: #409CFF;
            --success: #34C759;
            --danger: #FF3B30;
            --warning: #FF9500;
            --border: #38383a;
            --shadow: rgba(0, 0, 0, 0.5);
            --overlay: rgba(0, 0, 0, 0.7);
            --radius-sm: 10px;
            --radius-md: 14px;
            --radius-lg: 20px;
            --radius-xl: 24px;
        }

        [dir="rtl"] {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            min-height: 100vh;
            overflow-x: hidden;
            line-height: 1.5;
        }

        /* App Container */
        .app-container {
            max-width: 430px;
            margin: 0 auto;
            min-height: 100vh;
            position: relative;
            background: var(--bg-primary);
            overflow: hidden;
        }

        /* Screen Management */
        .screen {
            display: none;
            min-height: 100vh;
            padding: 20px;
            animation: fadeIn 0.3s ease;
        }

        .screen.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes slideIn {
            from { transform: translateX(100%); }
            to { transform: translateX(0); }
        }

        @keyframes slideOut {
            from { transform: translateX(0); }
            to { transform: translateX(-100%); }
        }

        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.5; }
        }

        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        /* Header */
        .header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 16px 0;
            margin-bottom: 20px;
        }

        .header-title {
            font-size: 28px;
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        .header-subtitle {
            color: var(--text-secondary);
            font-size: 14px;
            margin-top: 4px;
        }

        /* Buttons */
        .btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            width: 100%;
            padding: 16px 24px;
            border: none;
            border-radius: var(--radius-md);
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
            position: relative;
            overflow: hidden;
        }

        .btn:active {
            transform: scale(0.98);
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--accent), var(--accent-light));
            color: white;
            box-shadow: 0 4px 15px rgba(0, 122, 255, 0.4);
        }

        .btn-secondary {
            background: var(--bg-tertiary);
            color: var(--text-primary);
        }

        .btn-outline {
            background: transparent;
            border: 1.5px solid var(--border);
            color: var(--text-primary);
        }

        .btn-danger {
            background: var(--danger);
            color: white;
        }

        .btn-success {
            background: var(--success);
            color: white;
        }

        .btn-google {
            background: white;
            color: #202124;
            border: 1px solid #dadce0;
        }

        .btn-icon {
            width: 44px;
            height: 44px;
            padding: 0;
            border-radius: 12px;
            background: var(--bg-tertiary);
            color: var(--text-primary);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .btn-small {
            padding: 10px 18px;
            font-size: 14px;
        }

        .btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }

        .loading-spinner {
            width: 20px;
            height: 20px;
            border: 2px solid transparent;
            border-top-color: currentColor;
            border-radius: 50%;
            animation: spin 0.8s linear infinite;
        }

        /* Input Fields */
        .input-group {
            margin-bottom: 16px;
        }

        .input-label {
            display: block;
            font-size: 13px;
            font-weight: 500;
            color: var(--text-secondary);
            margin-bottom: 8px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .input-wrapper {
            position: relative;
            display: flex;
            align-items: center;
        }

        .input-field {
            width: 100%;
            padding: 16px;
            background: var(--bg-tertiary);
            border: 1.5px solid var(--border);
            border-radius: var(--radius-md);
            color: var(--text-primary);
            font-size: 16px;
            transition: all 0.2s ease;
            outline: none;
        }

        .input-field:focus {
            border-color: var(--accent);
            box-shadow: 0 0 0 3px rgba(0, 122, 255, 0.2);
        }

        .input-field::placeholder {
            color: var(--text-tertiary);
        }

        .input-icon {
            position: absolute;
            right: 16px;
            color: var(--text-secondary);
            cursor: pointer;
            transition: color 0.2s;
        }

        .input-icon:hover {
            color: var(--text-primary);
        }

        [dir="rtl"] .input-icon {
            right: auto;
            left: 16px;
        }

        /* Cards */
        .card {
            background: var(--bg-card);
            border-radius: var(--radius-lg);
            padding: 20px;
            margin-bottom: 16px;
            border: 1px solid var(--border);
        }

        .card-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 16px;
        }

        .card-title {
            font-size: 17px;
            font-weight: 600;
        }

        /* Auth Screens */
        .auth-container {
            display: flex;
            flex-direction: column;
            justify-content: center;
            min-height: calc(100vh - 40px);
            padding: 20px;
        }

        .auth-logo {
            text-align: center;
            margin-bottom: 40px;
        }

        .auth-logo-icon {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, var(--accent), var(--accent-light));
            border-radius: 22px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 16px;
            font-size: 36px;
            box-shadow: 0 8px 30px rgba(0, 122, 255, 0.35);
        }

        .auth-logo h1 {
            font-size: 28px;
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        .auth-logo p {
            color: var(--text-secondary);
            font-size: 15px;
            margin-top: 6px;
        }

        .auth-form {
            margin-bottom: 24px;
        }

        .auth-divider {
            display: flex;
            align-items: center;
            margin: 24px 0;
            color: var(--text-tertiary);
            font-size: 13px;
        }

        .auth-divider::before,
        .auth-divider::after {
            content: '';
            flex: 1;
            height: 1px;
            background: var(--border);
        }

        .auth-divider span {
            padding: 0 16px;
        }

        .auth-links {
            text-align: center;
            margin-top: 24px;
        }

        .auth-link {
            color: var(--accent);
            text-decoration: none;
            font-weight: 500;
            cursor: pointer;
            transition: opacity 0.2s;
        }

        .auth-link:hover {
            opacity: 0.8;
        }

        /* Dashboard */
        .dashboard-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 20px 0;
        }

        .greeting {
            font-size: 26px;
            font-weight: 700;
        }

        .user-avatar {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--accent), #5856D6);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
            font-size: 18px;
        }

        /* Stats Grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
            margin-bottom: 24px;
        }

        .stat-card {
            background: var(--bg-card);
            border-radius: var(--radius-lg);
            padding: 18px;
            border: 1px solid var(--border);
        }

        .stat-icon {
            width: 42px;
            height: 42px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            margin-bottom: 12px;
        }

        .stat-icon.blue { background: rgba(0, 122, 255, 0.15); color: var(--accent); }
        .stat-icon.green { background: rgba(52, 199, 89, 0.15); color: var(--success); }
        .stat-icon.orange { background: rgba(255, 149, 0, 0.15); color: var(--warning); }
        .stat-icon.purple { background: rgba(88, 86, 214, 0.15); color: #5856D6; }

        .stat-value {
            font-size: 24px;
            font-weight: 700;
        }

        .stat-label {
            font-size: 13px;
            color: var(--text-secondary);
            margin-top: 2px;
        }

        /* Search Bar */
        .search-bar {
            position: relative;
            margin-bottom: 20px;
        }

        .search-bar input {
            width: 100%;
            padding: 14px 16px 14px 48px;
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-lg);
            color: var(--text-primary);
            font-size: 15px;
            outline: none;
            transition: all 0.2s;
        }

        .search-bar input:focus {
            border-color: var(--accent);
        }

        .search-bar svg {
            position: absolute;
            left: 16px;
            top: 50%;
            transform: translateY(-50%);
            color: var(--text-secondary);
        }

        [dir="rtl"] .search-bar input {
            padding: 14px 48px 14px 16px;
        }

        [dir="rtl"] .search-bar svg {
            left: auto;
            right: 16px;
        }

        /* Category Pills */
        .category-scroll {
            display: flex;
            gap: 10px;
            overflow-x: auto;
            padding: 4px 0 20px;
            scrollbar-width: none;
            -ms-overflow-style: none;
        }

        .category-scroll::-webkit-scrollbar {
            display: none;
        }

        .category-pill {
            display: flex;
            align-items: center;
            gap: 8px;
            padding: 10px 18px;
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 25px;
            white-space: nowrap;
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.2s;
        }

        .category-pill.active {
            background: var(--accent);
            border-color: var(--accent);
            color: white;
        }

        .category-pill:hover:not(.active) {
            border-color: var(--accent);
        }

        /* Password Items */
        .password-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .password-item {
            display: flex;
            align-items: center;
            gap: 14px;
            padding: 16px;
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-lg);
            cursor: pointer;
            transition: all 0.2s;
        }

        .password-item:active {
            transform: scale(0.99);
            background: var(--bg-tertiary);
        }

        .item-icon {
            width: 48px;
            height: 48px;
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            flex-shrink: 0;
        }

        .item-info {
            flex: 1;
            min-width: 0;
        }

        .item-name {
            font-size: 16px;
            font-weight: 600;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .item-email {
            font-size: 13px;
            color: var(--text-secondary);
            margin-top: 2px;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .item-actions {
            display: flex;
            gap: 8px;
        }

        .action-btn {
            width: 38px;
            height: 38px;
            border-radius: 10px;
            background: var(--bg-tertiary);
            border: none;
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.2s;
        }

        .action-btn:hover {
            background: var(--accent);
            color: white;
        }

        /* Bottom Navigation */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100%;
            max-width: 430px;
            background: rgba(28, 28, 30, 0.95);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-top: 1px solid var(--border);
            padding: 8px 20px 28px;
            display: flex;
            justify-content: space-around;
            z-index: 100;
        }

        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 4px;
            padding: 8px 16px;
            border-radius: 12px;
            background: none;
            border: none;
            color: var(--text-secondary);
            cursor: pointer;
            transition: all 0.2s;
        }

        .nav-item.active {
            color: var(--accent);
        }

        .nav-item svg {
            width: 24px;
            height: 24px;
        }

        .nav-item span {
            font-size: 11px;
            font-weight: 500;
        }

        /* FAB Button */
        .fab-button {
            position: fixed;
            bottom: 100px;
            right: calc(50% - 195px);
            width: 56px;
            height: 56px;
            border-radius: 16px;
            background: linear-gradient(135deg, var(--accent), var(--accent-light));
            border: none;
            color: white;
            font-size: 28px;
            cursor: pointer;
            box-shadow: 0 6px 24px rgba(0, 122, 255, 0.45);
            transition: all 0.2s;
            z-index: 90;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .fab-button:active {
            transform: scale(0.95);
        }

        /* Modal */
        .modal-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: var(--overlay);
            z-index: 200;
            align-items: flex-end;
            justify-content: center;
        }

        .modal-overlay.active {
            display: flex;
            animation: fadeIn 0.2s ease;
        }

        .modal-content {
            width: 100%;
            max-width: 430px;
            max-height: 90vh;
            background: var(--bg-secondary);
            border-radius: var(--radius-xl) var(--radius-xl) 0 0;
            padding: 24px;
            overflow-y: auto;
            animation: slideUp 0.3s ease;
        }

        @keyframes slideUp {
            from { transform: translateY(100%); }
            to { transform: translateY(0); }
        }

        .modal-handle {
            width: 36px;
            height: 5px;
            background: var(--border);
            border-radius: 3px;
            margin: 0 auto 20px;
        }

        .modal-title {
            font-size: 20px;
            font-weight: 700;
            margin-bottom: 20px;
        }

        /* Toast Notifications */
        .toast-container {
            position: fixed;
            top: 60px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 300;
            display: flex;
            flex-direction: column;
            gap: 10px;
            width: 90%;
            max-width: 380px;
        }

        .toast {
            padding: 14px 20px;
            border-radius: var(--radius-md);
            font-size: 14px;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 10px;
            animation: toastIn 0.3s ease;
            box-shadow: 0 8px 30px var(--shadow);
        }

        .toast.success { background: var(--success); color: white; }
        .toast.error { background: var(--danger); color: white; }
        .toast.info { background: var(--accent); color: white; }
        .toast.warning { background: var(--warning); color: white; }

        @keyframes toastIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Password Detail Modal */
        .detail-header {
            display: flex;
            align-items: center;
            gap: 16px;
            margin-bottom: 24px;
        }

        .detail-icon {
            width: 56px;
            height: 56px;
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
        }

        .detail-name {
            font-size: 22px;
            font-weight: 700;
        }

        .detail-category {
            font-size: 14px;
            color: var(--text-secondary);
        }

        .detail-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 14px 0;
            border-bottom: 1px solid var(--border);
        }

        .detail-label {
            font-size: 14px;
            color: var(--text-secondary);
        }

        .detail-value {
            font-size: 14px;
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 8px;
            max-width: 60%;
            text-align: right;
            word-break: break-all;
        }

        [dir="ltr"] .detail-value {
            text-align: right;
        }

        [dir="rtl"] .detail-value {
            text-align: left;
        }

        /* PIN Screen */
        .pin-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            padding: 20px;
        }

        .pin-dots {
            display: flex;
            gap: 16px;
            margin: 40px 0;
        }

        .pin-dot {
            width: 16px;
            height: 16px;
            border-radius: 50%;
            background: var(--bg-tertiary);
            border: 2px solid var(--border);
            transition: all 0.2s;
        }

        .pin-dot.filled {
            background: var(--accent);
            border-color: var(--accent);
        }

        .pin-keypad {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
            width: 260px;
        }

        .pin-key {
            width: 76px;
            height: 76px;
            border-radius: 50%;
            background: var(--bg-tertiary);
            border: none;
            color: var(--text-primary);
            font-size: 26px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.15s;
        }

        .pin-key:active {
            background: var(--accent);
            transform: scale(0.95);
        }

        .pin-key.delete {
            background: transparent;
            color: var(--danger);
        }

        /* Settings */
        .settings-group {
            margin-bottom: 24px;
        }

        .settings-group-title {
            font-size: 13px;
            font-weight: 600;
            color: var(--text-secondary);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 12px;
            padding-left: 4px;
        }

        .setting-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 16px;
            background: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: var(--radius-md);
            margin-bottom: 8px;
            cursor: pointer;
            transition: all 0.2s;
        }

        .setting-item:active {
            background: var(--bg-tertiary);
        }

        .setting-left {
            display: flex;
            align-items: center;
            gap: 14px;
        }

        .setting-icon {
            width: 36px;
            height: 36px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 18px;
        }

        .setting-text h4 {
            font-size: 16px;
            font-weight: 500;
        }

        .setting-text p {
            font-size: 13px;
            color: var(--text-secondary);
            margin-top: 2px;
        }

        /* Toggle Switch */
        .toggle-switch {
            width: 51px;
            height: 31px;
            background: var(--bg-tertiary);
            border-radius: 16px;
            position: relative;
            cursor: pointer;
            transition: background 0.3s;
        }

        .toggle-switch.active {
            background: var(--success);
        }

        .toggle-switch::after {
            content: '';
            position: absolute;
            width: 27px;
            height: 27px;
            background: white;
            border-radius: 50%;
            top: 2px;
            left: 2px;
            transition: transform 0.3s;
            box-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }

        .toggle-switch.active::after {
            transform: translateX(20px);
        }

        /* Empty State */
        .empty-state {
            text-align: center;
            padding: 60px 20px;
        }

        .empty-state svg {
            width: 80px;
            height: 80px;
            color: var(--text-tertiary);
            margin-bottom: 20px;
        }

        .empty-state h3 {
            font-size: 20px;
            font-weight: 600;
            margin-bottom: 8px;
        }

        .empty-state p {
            color: var(--text-secondary);
            font-size: 15px;
        }

        /* Select Dropdown */
        .select-wrapper {
            position: relative;
        }

        .select-field {
            width: 100%;
            padding: 16px;
            background: var(--bg-tertiary);
            border: 1.5px solid var(--border);
            border-radius: var(--radius-md);
            color: var(--text-primary);
            font-size: 16px;
            appearance: none;
            cursor: pointer;
            outline: none;
        }

        .select-field:focus {
            border-color: var(--accent);
        }

        .select-arrow {
            position: absolute;
            right: 16px;
            top: 50%;
            transform: translateY(-50%);
            pointer-events: none;
            color: var(--text-secondary);
        }

        [dir="rtl"] .select-arrow {
            right: auto;
            left: 16px;
        }

        /* Textarea */
        .textarea-field {
            width: 100%;
            padding: 16px;
            background: var(--bg-tertiary);
            border: 1.5px solid var(--border);
            border-radius: var(--radius-md);
            color: var(--text-primary);
            font-size: 15px;
            resize: vertical;
            min-height: 80px;
            outline: none;
            font-family: inherit;
        }

        .textarea-field:focus {
            border-color: var(--accent);
        }

        /* Trash Section */
        .trash-empty {
            text-align: center;
            padding: 40px 20px;
            color: var(--text-secondary);
        }

        /* Language Toggle */
        .lang-toggle {
            display: flex;
            background: var(--bg-tertiary);
            border-radius: 10px;
            padding: 4px;
            gap: 4px;
        }

        .lang-option {
            flex: 1;
            padding: 10px;
            border: none;
            background: transparent;
            color: var(--text-secondary);
            border-radius: 8px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.2s;
        }

        .lang-option.active {
            background: var(--accent);
            color: white;
        }

        /* Fingerprint Button */
        .fingerprint-btn {
            width: 72px;
            height: 72px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--accent), var(--accent-light));
            border: none;
            color: white;
            font-size: 32px;
            cursor: pointer;
            box-shadow: 0 6px 24px rgba(0, 122, 255, 0.4);
            transition: all 0.2s;
            margin: 20px 0;
        }

        .fingerprint-btn:active {
            transform: scale(0.95);
        }

        /* Strength Indicator */
        .strength-bar {
            display: flex;
            gap: 4px;
            margin-top: 8px;
        }

        .strength-segment {
            flex: 1;
            height: 4px;
            background: var(--bg-tertiary);
            border-radius: 2px;
            transition: background 0.3s;
        }

        .strength-segment.weak { background: var(--danger); }
        .strength-segment.medium { background: var(--warning); }
        .strength-segment.strong { background: var(--success); }

        /* Responsive adjustments */
        @media (max-width: 430px) {
            .app-container {
                max-width: 100%;
            }
            
            .fab-button {
                right: 20px;
            }
            
            .bottom-nav {
                max-width: 100%;
            }
        }

        /* Scrollbar styling */
        ::-webkit-scrollbar {
            width: 4px;
        }

        ::-webkit-scrollbar-track {
            background: transparent;
        }

        ::-webkit-scrollbar-thumb {
            background: var(--border);
            border-radius: 4px;
        }

        /* Utility classes */
        .hidden { display: none !important; }
        .mt-2 { margin-top: 8px; }
        .mt-4 { margin-top: 16px; }
        .mb-4 { margin-bottom: 16px; }
        .text-center { text-align: center; }
        .flex-center { display: flex; align-items: center; justify-content: center; }
    </style>
</head>
<body>
    <div class="app-container" id="app">
        <!-- Toast Container -->
        <div class="toast-container" id="toastContainer"></div>

        <!-- Splash/Loading Screen -->
        <div class="screen active" id="splashScreen">
            <div class="auth-container">
                <div class="auth-logo">
                    <div class="auth-logo-icon">🔐</div>
                    <h1>Secure Vault</h1>
                    <p id="splashText">Loading...</p>
                </div>
                <div style="text-align:center;">
                    <div class="loading-spinner" style="width:30px;height:30px;border-width:3px;"></div>
                </div>
            </div>
        </div>

        <!-- Login Screen -->
        <div class="screen" id="loginScreen">
            <div class="auth-container">
                <div class="auth-logo">
                    <div class="auth-logo-icon">🔐</div>
                    <h1 data-i18n="welcomeBack">Welcome Back</h1>
                    <p data-i18n="loginSubtitle">Sign in to your secure vault</p>
                </div>

                <form class="auth-form" id="loginForm" onsubmit="handleLogin(event)">
                    <div class="input-group">
                        <label class="input-label" data-i18n="email">Email</label>
                        <div class="input-wrapper">
                            <input type="email" class="input-field" id="loginEmail" placeholder="Enter your email" required autocomplete="email">
                        </div>
                    </div>

                    <div class="input-group">
                        <label class="input-label" data-i18n="password">Password</label>
                        <div class="input-wrapper">
                            <input type="password" class="input-field" id="loginPassword" placeholder="Enter your password" required autocomplete="current-password">
                            <span class="input-icon" onclick="togglePasswordVisibility('loginPassword', this)">
                                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
                            </span>
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary" id="loginBtn">
                        <span data-i18n="signIn">Sign In</span>
                    </button>
                </form>

                <div class="auth-links">
                    <a class="auth-link" onclick="showScreen('forgotPasswordScreen')" data-i18n="forgotPassword">Forgot Password?</a>
                </div>

                <div class="auth-divider"><span data-i18n="orContinueWith">or continue with</span></div>

                <button class="btn btn-google" onclick="handleGoogleLogin()">
                    <svg width="20" height="20" viewBox="0 0 24 24"><path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92a5.06 5.06 0 01-2.2 3.32v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.1z"/><path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/><path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/><path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/></svg>
                    <span data-i18n="googleSignIn">Google Sign In</span>
                </button>

                <button class="btn btn-outline mt-4" onclick="showFingerprintAuth()">
                    🔑 <span data-i18n="useBiometric">Use Biometric / PIN</span>
                </button>

                <p class="text-center mt-4" style="color:var(--text-secondary);">
                    <span data-i18n="noAccount">Don't have an account? </span>
                    <a class="auth-link" onclick="showScreen('signupScreen')" data-i18n="createAccount">Create Account</a>
                </p>
            </div>
        </div>

        <!-- Signup Screen -->
        <div class="screen" id="signupScreen">
            <div class="auth-container" style="justify-content:flex-start;padding-top:60px;">
                <div class="auth-logo" style="margin-bottom:30px;">
                    <div class="auth-logo-icon">🔐</div>
                    <h1 data-i18n="createAccount">Create Account</h1>
                    <p data-i18n="signupSubtitle">Start securing your passwords</p>
                </div>

                <form class="auth-form" id="signupForm" onsubmit="handleSignup(event)">
                    <div class="input-group">
                        <label class="input-label" data-i18n="fullName">Full Name</label>
                        <input type="text" class="input-field" id="signupName" placeholder="Enter your name" required>
                    </div>

                    <div class="input-group">
                        <label class="input-label" data-i18n="email">Email</label>
                        <input type="email" class="input-field" id="signupEmail" placeholder="Enter your email" required>
                    </div>

                    <div class="input-group">
                        <label class="input-label" data-i18n="password">Password</label>
                        <div class="input-wrapper">
                            <input type="password" class="input-field" id="signupPassword" placeholder="Create a strong password" required oninput="checkPasswordStrength(this.value)">
                            <span class="input-icon" onclick="togglePasswordVisibility('signupPassword', this)">
                                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
                            </span>
                        </div>
                        <div class="strength-bar" id="strengthBar">
                            <div class="strength-segment"></div>
                            <div class="strength-segment"></div>
                            <div class="strength-segment"></div>
                            <div class="strength-segment"></div>
                        </div>
                    </div>

                    <div class="input-group">
                        <label class="input-label" data-i18n="confirmPassword">Confirm Password</label>
                        <input type="password" class="input-field" id="signupConfirmPassword" placeholder="Confirm your password" required>
                    </div>

                    <button type="submit" class="btn btn-primary" id="signupBtn">
                        <span data-i18n="createAccountBtn">Create Account</span>
                    </button>
                </form>

                <p class="text-center mt-4" style="color:var(--text-secondary);">
                    <span data-i18n="hasAccount">Already have an account? </span>
                    <a class="auth-link" onclick="showScreen('loginScreen')" data-i18n="signInLink">Sign In</a>
                </p>
            </div>
        </div>

        <!-- Forgot Password Screen -->
        <div class="screen" id="forgotPasswordScreen">
            <div class="auth-container">
                <button class="btn-icon" onclick="showScreen('loginScreen')" style="position:absolute;top:20px;left:20px;">
                    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M19 12H5M12 19l-7-7 7-7"/></svg>
                </button>

                <div class="auth-logo" style="margin-top:60px;">
                    <div class="auth-logo-icon">🔑</div>
                    <h1 data-i18n="forgotPasswordTitle">Forgot Password?</h1>
                    <p data-i18n="forgotPasswordDesc">Enter your email to reset your password</p>
                </div>

                <form class="auth-form" onsubmit="handleForgotPassword(event)">
                    <div class="input-group">
                        <label class="input-label" data-i18n="email">Email</label>
                        <input type="email" class="input-field" id="resetEmail" placeholder="Enter your email" required>
                    </div>

                    <button type="submit" class="btn btn-primary" id="resetBtn">
                        <span data-i18n="sendResetLink">Send Reset Link</span>
                    </button>
                </form>

                <p class="text-center mt-4">
                    <a class="auth-link" onclick="showScreen('loginScreen')" data-i18n="backToLogin">Back to Login</a>
                </p>
            </div>
        </div>

        <!-- PIN Setup Screen -->
        <div class="screen" id="pinSetupScreen">
            <div class="pin-container">
                <h2 style="font-size:24px;font-weight:700;margin-bottom:8px;" data-i18n="setupPin">Setup PIN Code</h2>
                <p style="color:var(--text-secondary);" data-i18n="pinDesc">Create a 4-digit PIN for quick access</p>

                <div class="pin-dots" id="pinDots">
                    <div class="pin-dot"></div>
                    <div class="pin-dot"></div>
                    <div class="pin-dot"></div>
                    <div class="pin-dot"></div>
                </div>

                <p id="pinStatus" style="color:var(--accent);min-height:24px;margin-bottom:20px;"></p>

                <div class="pin-keypad">
                    <button class="pin-key" onclick="enterPinDigit(1)">1</button>
                    <button class="pin-key" onclick="enterPinDigit(2)">2</button>
                    <button class="pin-key" onclick="enterPinDigit(3)">3</button>
                    <button class="pin-key" onclick="enterPinDigit(4)">4</button>
                    <button class="pin-key" onclick="enterPinDigit(5)">5</button>
                    <button class="pin-key" onclick="enterPinDigit(6)">6</button>
                    <button class="pin-key" onclick="enterPinDigit(7)">7</button>
                    <button class="pin-key" onclick="enterPinDigit(8)">8</button>
                    <button class="pin-key" onclick="enterPinDigit(9)">9</button>
                    <button class="pin-key delete" onclick="deletePinDigit()">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 4H8l-7 8 7 8h13a2 2 0 002-2V6a2 2 0 00-2-2z"/><line x1="18" y1="9" x2="12" y2="15"/><line x1="12" y1="9" x2="18" y2="15"/></svg>
                    </button>
                    <button class="pin-key" onclick="enterPinDigit(0)">0</button>
                    <button class="pin-key" onclick="clearPin()">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 6h18M19 6v14a2 2 0 01-2 2H7a2 2 0 01-2-2V6m3 0V4a2 2 0 012-2h4a2 2 0 012 2v2"/></svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- PIN Unlock Screen -->
        <div class="screen" id="pinUnlockScreen">
            <div class="pin-container">
                <h2 style="font-size:24px;font-weight:700;margin-bottom:8px;" data-i18n="enterPin">Enter PIN</h2>
                <p style="color:var(--text-secondary);" data-i18n="enterPinDesc">Enter your 4-digit PIN code</p>

                <div class="pin-dots" id="unlockPinDots">
                    <div class="pin-dot"></div>
                    <div class="pin-dot"></div>
                    <div class="pin-dot"></div>
                    <div class="pin-dot"></div>
                </div>

                <p id="unlockPinError" style="color:var(--danger);min-height:24px;margin-bottom:20px;"></p>

                <button class="fingerprint-btn" onclick="attemptFingerprint()" id="fingerprintBtn">
                    🖐️
                </button>
                <p style="color:var(--text-secondary);font-size:14px;" data-i18n="orUseFingerprint">or use fingerprint</p>

                <div class="pin-keypad" style="margin-top:30px;">
                    <button class="pin-key" onclick="enterUnlockPinDigit(1)">1</button>
                    <button class="pin-key" onclick="enterUnlockPinDigit(2)">2</button>
                    <button class="pin-key" onclick="enterUnlockPinDigit(3)">3</button>
                    <button class="pin-key" onclick="enterUnlockPinDigit(4)">4</button>
                    <button class="pin-key" onclick="enterUnlockPinDigit(5)">5</button>
                    <button class="pin-key" onclick="enterUnlockPinDigit(6)">6</button>
                    <button class="pin-key" onclick="enterUnlockPinDigit(7)">7</button>
                    <button class="pin-key" onclick="enterUnlockPinDigit(8)">8</button>
                    <button class="pin-key" onclick="enterUnlockPinDigit(9)">9</button>
                    <button class="pin-key delete" onclick="deleteUnlockPinDigit()">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 4H8l-7 8 7 8h13a2 2 0 002-2V6a2 2 0 00-2-2z"/><line x1="18" y1="9" x2="12" y2="15"/><line x1="12" y1="9" x2="18" y2="15"/></svg>
                    </button>
                    <button class="pin-key" onclick="enterUnlockPinDigit(0)">0</button>
                    <button class="pin-key" onclick="logout()">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 21H5a2 2 0 01-2-2V5a2 2 0 012-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- Dashboard Screen -->
        <div class="screen" id="dashboardScreen" style="padding-bottom:120px;">
            <div class="dashboard-header">
                <div>
                    <h1 class="greeting" id="greetingText">Hello!</h1>
                    <p class="header-subtitle" data-i18n="vaultSecure">Your vault is secured</p>
                </div>
                <div class="user-avatar" id="userAvatar">U</div>
            </div>

            <!-- Stats Grid -->
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-icon blue">🔑</div>
                    <div class="stat-value" id="totalPasswords">0</div>
                    <div class="stat-label" data-i18n="totalPasswords">Total Passwords</div>
                </div>
                <div class="stat-card">
                    <div class="stat-icon green">⭐</div>
                    <div class="stat-value" id="favoriteCount">0</div>
                    <div class="stat-label" data-i18n="favorites">Favorites</div>
                </div>
                <div class="stat-card">
                    <div class="stat-icon orange">🗂️</div>
                    <div class="stat-value" id="categoryCount">8</div>
                    <div class="stat-label" data-i18n="categories">Categories</div>
                </div>
                <div class="stat-card">
                    <div class="stat-icon purple">🛡️</div>
                    <div class="stat-value" id="securityScore">100%</div>
                    <div class="stat-label" data-i18n="secure">Secure</div>
                </div>
            </div>

            <!-- Search -->
            <div class="search-bar">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
                <input type="text" id="searchInput" placeholder="Search passwords..." oninput="filterPasswords(this.value)" data-i18n-placeholder="searchPlaceholder">
            </div>

            <!-- Categories -->
            <div class="category-scroll" id="categoryScroll">
                <div class="category-pill active" data-category="all" onclick="selectCategory(this)">
                    📋 <span data-i18n="all">All</span>
                </div>
                <div class="category-pill" data-category="social" onclick="selectCategory(this)">
                    💬 <span>Social</span>
                </div>
                <div class="category-pill" data-category="gaming" onclick="selectCategory(this)">
                    🎮 <span>Gaming</span>
                </div>
                <div class="category-pill" data-category="finance" onclick="selectCategory(this)">
                    💰 <span>Finance</span>
                </div>
                <div class="category-pill" data-category="developer" onclick="selectCategory(this)">
                    💻 <span>Developer</span>
                </div>
                <div class="category-pill" data-category="shopping" onclick="selectCategory(this)">
                    🛒 <span>Shopping</span>
                </div>
                <div class="category-pill" data-category="email" onclick="selectCategory(this)">
                    📧 <span>Email</span>
                </div>
                <div class="category-pill" data-category="work" onclick="selectCategory(this)">
                    💼 <span>Work</span>
                </div>
                <div class="category-pill" data-category="other" onclick="selectCategory(this)">
                    📁 <span>Other</span>
                </div>
            </div>

            <!-- Recent Passwords -->
            <h3 style="font-size:18px;font-weight:700;margin:20px 0 16px;" data-i18n="recentPasswords">Recent Passwords</h3>
            <div class="password-list" id="passwordList">
                <!-- Dynamic content -->
            </div>

            <div class="empty-state hidden" id="emptyState">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0110 0v4"/></svg>
                <h3 data-i18n="noPasswords">No Passwords Yet</h3>
                <p data-i18n="addFirstPassword">Tap + to add your first password</p>
            </div>

            <!-- FAB Button -->
            <button class="fab-button" onclick="openAddPasswordModal()">+</button>

            <!-- Bottom Navigation -->
            <nav class="bottom-nav">
                <button class="nav-item active" onclick="switchTab('dashboard')">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
                    <span data-i18n="home">Home</span>
                </button>
                <button class="nav-item" onclick="switchTab('categories')">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>
                    <span data-i18n="categoriesNav">Categories</span>
                </button>
                <button class="nav-item" onclick="switchTab('trash')">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"/><path d="M19 6v14a2 2 0 01-2 2H7a2 2 0 01-2-2V6m3 0V4a2 2 0 012-2h4a2 2 0 012 2v2"/></svg>
                    <span data-i18n="trash">Trash</span>
                </button>
                <button class="nav-item" onclick="switchTab('settings')">
                    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 010 2.83 2 2 0 01-2.83 0l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 01-2 2 2 2 0 01-2-2v-.09A1.65 1.65 0 009 19.4a1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 01-2.83 0 2 2 0 010-2.83l.06-.06a1.65 1.65 0 00.33-1.82 1.65 1.65 0 00-1.51-1H3a2 2 0 01-2-2 2 2 0 012-2h.09A1.65 1.65 0 004.6 9a1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 010-2.83 2 2 0 012.83 0l.06.06a1.65 1.65 0 001.82.33H9a1.65 1.65 0 001-1.51V3a2 2 0 012-2 2 2 0 012 2v.09a1.65 1.65 0 001 1.51 1.65 1.65 0 001.82-.33l.06-.06a2 2 0 012.83 0 2 2 0 010 2.83l-.06.06a1.65 1.65 0 00-.33 1.82V9a1.65 1.65 0 001.51 1H21a2 2 0 012 2 2 2 0 01-2 2h-.09a1.65 1.65 0 00-1.51 1z"/></svg>
                    <span data-i18n="settings">Settings</span>
