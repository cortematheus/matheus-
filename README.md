<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechStock - Gestão de Produtos</title>
    <style>
        /* Variables and Theme Definitions */
        :root {
            --bg-primary: #f4f7f6;
            --bg-card: #ffffff;
            --text-main: #2c3e50;
            --text-muted: #7f8c8d;
            --accent-color: #3498db;
            --accent-hover: #2980b9;
            --border-color: #e2e8f0;
            --success-color: #2ecc71;
            --danger-color: #e74c3c;
            --shadow: 0 4px 6px rgba(0,0,0,0.05), 0 1px 3px rgba(0,0,0,0.1);
        }

        /* Dark Theme Activation via Checkbox Trick */
        #theme-toggle:checked ~ .app-container {
            --bg-primary: #1a1a1a;
            --bg-card: #2d2d2d;
            --text-main: #f5f6fa;
            --text-muted: #a0aec0;
            --border-color: #4a5568;
            --shadow: 0 4px 6px rgba(0,0,0,0.3);
        }

        /* Base Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            transition: background-color 0.3s, color 0.3s, border-color 0.3s;
        }

        body {
            background-color: var(--bg-primary);
            color: var(--text-main);
            min-height: 100vh;
        }

        /* Hide Theme Checkbox Controller */
        #theme-toggle {
            display: none;
        }

        /* Header Styles */
        header {
            background-color: var(--bg-card);
            border-bottom: 2px solid var(--border-color);
            padding: 1rem 2rem;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: var(--shadow);
        }

        .header-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .logo-area {
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .logo-icon {
            background: linear-gradient(135deg, var(--accent-color), #8e44ad);
            color: white;
            width: 40px;
            height: 40px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 8px;
            font-weight: bold;
            font-size: 1.2rem;
        }

        .logo-area h1 {
            font-size: 1.5rem;
            font-weight: 700;
        }

        /* Navigation Menu */
        nav ul {
            display: flex;
            list-style: none;
            gap: 1.5rem;
            align-items: center;
        }

        nav a {
            text-decoration: none;
            color: var(--text-main);
            font-weight: 600;
            font-size: 0.95rem;
            padding: 0.5rem 0.75rem;
            border-radius: 4px;
        }

        nav a:hover {
            background-color: var(--border-color);
            color: var(--accent-color);
        }

        /* Theme Switcher Button Style */
        .theme-btn {
            cursor: pointer;
            padding: 0.5rem 1rem;
            background-color: var(--border-color);
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            user-select: none;
        }

        /* Layout Grid */
        main {
            max-width: 1200px;
            margin: 2rem auto;
            padding: 0 1rem;
            display: grid;
            grid-template-columns: 1fr;
            gap: 2rem;
        }

        @media(min-width: 992px) {
            main {
                grid-template-columns: 400px 1fr;
            }
        }

        /* Form & Table Cards general styles */
        section {
            background-color: var(--bg-card);
            border-radius: 12px;
            padding: 1.5rem;
            box-shadow: var(--shadow);
            border: 1px solid var(--border-color);
        }

        section h2 {
            font-size: 1.25rem;
            margin-bottom: 1.5rem;
            padding-bottom: 0.5rem;
            border-bottom: 2px solid var(--border-color);
            color: var(--accent-color);
        }

        /* Form Details */
        fieldset {
            border: none;
        }

        .form-group {
            margin-bottom: 1.25rem;
            position: relative;
        }

        label {
            display: block;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 0.5rem;
            color: var(--text-main);
        }

        /* Form Inputs & Icons */
        .input-wrapper {
            position: relative;
            display: flex;
            align-items: center;
        }

        .input-wrapper .icon {
            position: absolute;
            left: 10px;
            color: var(--text-muted);
            font-style: normal;
            font-size: 1rem;
        }

        input[type="text"],
        input[type="number"],
        input[type="date"],
        select,
        textarea {
            width: 100%;
            padding: 0.65rem 0.65rem 0.65rem 2.2rem;
            border: 1px solid var(--border-color);
            border-radius: 6px;
            background-color: var(--bg-primary);
            color: var(--text-main);
            font-size: 0.9rem;
            outline: none;
        }

        textarea {
            padding: 0.65rem;
            resize: vertical;
            min-height: 80px;
        }

        input:focus, select:focus, textarea:focus {
            border-color: var(--accent-color);
            box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.15);
        }

        /* Radio & Checkbox Adjustments */
        .radio-group {
            display: flex;
            gap: 1.5rem;
            margin-top: 0.5rem;
        }

        .radio-label, .checkbox-label {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-weight: 500;
            cursor: pointer;
        }

        .checkbox-group {
            margin: 1.5rem 0;
        }

        /* Form Buttons Control */
        .form-actions {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
        }

        button {
            padding: 0.75rem;
            border: none;
            border-radius: 6px;
            font-weight: 600;
            cursor: pointer;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
        }

        button[type="submit"] {
            background-color: var(--accent-color);
            color: white;
        }

        button[type="submit"]:hover {
            background-color: var(--accent-hover);
        }

        button[type="reset"] {
            background-color: var(--border-color);
            color: var(--text-main);
        }

        button[type="reset"]:hover {
            filter: brightness(0.9);
        }

        /* Table Responsive Wrappers */
        .table-container {
            overflow-x: auto;
            width: 100%;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            font-size: 0.85rem;
        }

        th, td {
            padding: 0.85rem 1rem;
            border-bottom: 1px solid var(--border-color);
            white-space: nowrap;
        }

        th {
            background-color: var(--bg-primary);
            color: var(--text-main);
            font-weight: 700;
            text-transform: uppercase;
            font-size: 0.75rem;
            letter-spacing: 0.5px;
        }

        tbody tr:hover {
            background-color: rgba(52, 152, 219, 0.05);
        }

        /* Badges inside table */
        .badge {
            padding: 0.25rem 0.5rem;
            border-radius: 12px;
            font-size: 0.75rem;
            font-weight: 600;
            display: inline-block;
        }

        .badge-success {
            background-color: rgba(46, 204, 113, 0.15);
            color: var(--success-color);
        }

        .badge-danger {
            background-color: rgba(231, 76, 60, 0.15);
            color: var(--danger-color);
        }

        tfoot td {
            font-weight: bold;
            background-color: var(--bg-primary);
        }

        /* Footer Area */
        footer {
            background-color: var(--bg-card);
            border-top: 1px solid var(--border-color);
            padding: 1.5rem;
            margin-top: 4rem;
            text-align: center;
            font-size: 0.85rem;
            color: var(--text-muted);
            line-height: 1.6;
        }

        footer p {
            max-width: 600px;
            margin: 0 auto;
        }
    </style>
</head>
<body>

    <!-- Hidden control input for the dark mode -->
    <input type="checkbox" id="theme-toggle">

    <!-- Global Layout Wrapper -->
    <div class="app-container">

        <!-- Header block element -->
        <header>
            <div class="header-container">
                <div class="logo-area">
                    <div class="logo-icon">📦</div>
                    <div>
                        <h1>TechStock</h1>
                    </div>
                </div>
                
                <!-- Extra menu navigation content inside header -->
                <nav>
                    <ul>
                        <li><a href="#cadastro">Cadastro</a></li>
                        <li><a href="#estoque">Estoque Atual</a></li>
                        <li>
