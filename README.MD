<!DOCTYPE htmgil>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GitHub Command Center - VS Code</title>
    <link rel="stylesheet" href="style.css">
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>

    <div class="vscode-container">
        <!-- Sidebar / Activity Bar Simulator -->
        <div class="activity-bar">
            <i class="fa-solid fa-code active" title="Explorer"></i>
            <i class="fa-solid fa-code-branch" title="Source Control"></i>
            <i class="fa-solid fa-gear" title="Settings"></i>
        </div>

        <!-- Main Panel Content -->
        <div class="main-panel">
            <!-- Header -->
            <div class="panel-header">
                <div class="title-area">
                    <i class="fa-brands fa-github"></i>
                    <h2>GitHub Command Center</h2>
                </div>
                <span class="repo-badge"><i class="fa-solid fa-folder-open"></i> main / workspace</span>
            </div>

            <!-- Dashboard Grid -->
            <div class="dashboard-grid">
                
                <!-- Quick Actions Card -->
                <div class="card">
                    <h3><i class="fa-solid fa-bolt"></i> Quick Git Actions</h3>
                    <div class="button-group">
                        <button class="vscode-btn" onclick="runCommand('git init')">
                            <i class="fa-solid fa-play"></i> git init
                        </button>
                        <button class="vscode-btn" onclick="runCommand('git add .')">
                            <i class="fa-solid fa-plus"></i> git add .
                        </button>
                        <button class="vscode-btn" onclick="runCommand('git commit -m &quot;update&quot;')">
                            <i class="fa-solid fa-floppy-disk"></i> git commit
                        </button>
                        <button class="vscode-btn primary" onclick="runCommand('git push origin main')">
                            <i class="fa-solid fa-cloud-arrow-up"></i> git push
                        </button>
                    </div>
                </div>

                <!-- Remote & Branching Card -->
                <div class="card">
                    <h3><i class="fa-solid fa-code-fork"></i> Remote & Branching</h3>
                    <div class="button-group">
                        <button class="vscode-btn" onclick="runCommand('git status')">
                            <i class="fa-solid fa-circle-info"></i> git status
                        </button>
                        <button class="vscode-btn" onclick="runCommand('git pull origin main')">
                            <i class="fa-solid fa-cloud-arrow-down"></i> git pull
                        </button>
                        <button class="vscode-btn" onclick="runCommand('git branch -M main')">
                            <i class="fa-solid fa-code-branch"></i> Rename Branch
                        </button>
                        <button class="vscode-btn" onclick="runCommand('git remote add origin &lt;url&gt;')">
                            <i class="fa-solid fa-link"></i> Add Remote
                        </button>
                    </div>
                </div>

                <!-- Advanced & Logs Card -->
                <div class="card full-width">
                    <h3><i class="fa-solid fa-terminal"></i> History & Logs</h3>
                    <div class="button-group horizontal">
                        <button class="vscode-btn" onclick="runCommand('git log --oneline --graph')">
                            <i class="fa-solid fa-timeline"></i> View Graph Log
                        </button>
                        <button class="vscode-btn" onclick="runCommand('git stash')">
                            <i class="fa-solid fa-box-archive"></i> git stash
                        </button>
                        <button class="vscode-btn" onclick="runCommand('git stash pop')">
                            <i class="fa-solid fa-box-open"></i> git stash pop
                        </button>
                        <button class="vscode-btn danger" onclick="runCommand('git reset --hard HEAD')">
                            <i class="fa-solid fa-triangle-exclamation"></i> Hard Reset
                        </button>
                    </div>
                </div>

            </div>

            <!-- Integrated Terminal Output Simulation -->
            <div class="terminal-section">
                <div class="terminal-header">
                    <span><i class="fa-solid fa-terminal"></i> TERMINAL (VS Code Integrated)</span>
                    <button class="clear-btn" onclick="clearTerminal()">Clear</button>
                </div>
                <div class="terminal-body" id="terminalOutput">
                    <p class="terminal-prompt">$ VS Code GitHub extension loaded successfully. Ready for commands...</p>
                </div>
            </div>

        </div>
    </div>

    <script>
        function runCommand(commandText) {
            const terminal = document.getElementById('terminalOutput');
            const newLog = document.createElement('p');
            newLog.innerHTML = `<span style="color: #4EC9B0;">$</span> ${commandText} <br><span style="color: #6A9955;">> Executed successfully.</span>`;
            terminal.appendChild(newLog);
            terminal.scrollTop = terminal.scrollHeight;
        }

        function clearTerminal() {
            document.getElementById('terminalOutput').innerHTML = '<p class="terminal-prompt">$ Terminal cleared.</p>';
        }
    </script>
</body>
</html>