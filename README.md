# ----- CLEAN & PREP CURRENT FOLDER (jubilant-succotash) -----
$ErrorActionPreference = 'Stop'

Write-Host "CWD:" (Get-Location).Path
Get-ChildItem -Force | Select Name,Mode,Length | Format-Table -AutoSize

# 1) Make sure we’re in a Node project; if not, search OneDrive for TheAgentMystery
if (-not (Test-Path -LiteralPath "package.json")) {
  Write-Host "No package.json here. Searching your OneDrive for TheAgentMystery-like folders..." -Foreground Yellow
  $roots = Get-ChildItem -Directory 'C:\Users\user' | Where-Object Name -like 'OneDrive*'
  $hits = foreach ($r in $roots) {
    Get-ChildItem -LiteralPath $r.FullName -Directory -Recurse -Depth 6 -ErrorAction SilentlyContinue |
      Where-Object { $_.Name -like '*TheAgentMystery*' -or $_.Name -like '*Mystery*' } |
      Select-Object -ExpandProperty FullName
  }
  $hits | Sort-Object -Unique
  throw "This folder is not a Node project. Use one of the found paths above (if any), then rerun."
}

# 2) Detect framework (Vite vs Next)
$pkg = Get-Content package.json -Raw | ConvertFrom-Json
$deps = @()
if ($pkg.PSObject.Properties.Name -contains 'dependencies')     { $deps += $pkg.dependencies.PSObject.Properties.Name }
if ($pkg.PSObject.Properties.Name -contains 'devDependencies')  { $deps += $pkg.devDependencies.PSObject.Properties.Name }
$isVite = $deps -contains 'vite'
$isNext = $deps -contains 'next'
$buildOutDir = if ($isNext) {'.next'} elseif ($isVite) {'dist'} else {'build'}

# 3) Quick backup (next to this folder)
if (-not (Test-Path '..\TheAgentMystery_backup.zip')) {
  Compress-Archive -LiteralPath . -DestinationPath ..\TheAgentMystery_backup.zip -Force
  Write-Host "Backup created: ..\TheAgentMystery_backup.zip"
}

# 4) Clean safe junk
$junk = @('node_modules','.pnpm-store','.yarn/cache','.cache','.parcel-cache','.turbo','.next','out','dist','build','coverage','.vercel/output','.svelte-kit','.vite')
$junk | ForEach-Object { if (Test-Path $_) { Remove-Item $_ -Recurse -Force -ErrorAction SilentlyContinue } }
Get-ChildItem -Recurse -Include *.log,*.log.*,npm-debug.log*,yarn-error.log,Thumbs.db,.DS_Store -File -ErrorAction SilentlyContinue | Remove-Item -Force

# 5) Solid .gitignore (overwrites/creates)
$gi = @"
# dependencies & caches
node_modules/
.pnpm-store/
.yarn/cache/
.cache/
.parcel-cache/
.turbo/
.next/
out/
dist/
build/
coverage/
.vite/
.svelte-kit/
.vercel/output/

# logs
*.log
*.log.*
npm-debug.log*
yarn-error.log

# env
.env
.env.*
!.env.example

# OS/editor
.DS_Store
Thumbs.db
.vscode/*
!.vscode/extensions.json
!.vscode/settings.json

# local archives
archive_not_in_repo/
"@
Set-Content -LiteralPath ".gitignore" -Value $gi -NoNewline

# 6) Create .env.example from .env (safe placeholders)
if (Test-Path ".env") {
  (Get-Content ".env") | ForEach-Object {
    if ($_ -match '^\s*#' -or $_ -match '^\s*$') { $_ }
    elseif ($_ -match '^\s*([A-Za-z_][A-Za-z0-9_]*)=') { "$($matches[1])=__SET_ME__" }
    else { $_ }
  } | Set-Content ".env.example"
}

# 7) Install & build test
if (Get-Command pnpm -ErrorAction SilentlyContinue) { pnpm install } elseif (Get-Command yarn -ea SilentlyContinue) { yarn install } else { npm ci }
if ($pkg.scripts.PSObject.Properties.Name -contains 'build') { npm run build } else { Write-Host "No build script found — skipping build test." -Foreground Yellow }

# 8) Git init & first commit (skip if already a repo)
if (-not (Test-Path ".git")) {
  git init
  git checkout -b main
  git add .
  git commit -m "chore: clean and prep jubilant-succotash for TheAgentMystery deploy"
}

Write-Host "✅ Done. Detected framework:" (if ($isNext) {'Next.js'} elseif ($isVite) {'Vite'} else {'Other/Unknown'}) " | Build dir: $buildOutDir"
