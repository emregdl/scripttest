# === Ayarlar ===
$Folder    = 'C:\driver'
$ScriptDir = 'C:\scripts'
$Script    = Join-Path $ScriptDir 'run-driver.ps1'
$TaskName  = 'Load-C-driver-OnStartup'

# Klasörleri hazırla
New-Item -ItemType Directory -Path $ScriptDir -Force | Out-Null

# Çalışma betiğini yaz
@'
# C:\scripts\run-driver.ps1
Set-StrictMode -Version Latest
$ErrorActionPreference = 'Continue'
$Folder = "C:\driver"
$Log    = "C:\scripts\run-driver.log"

"`n==== $(Get-Date -Format s) - Startup run ====" | Out-File -FilePath $Log -Append

if (-not (Test-Path -LiteralPath $Folder)) {
  "Folder not found: $Folder" | Out-File -FilePath $Log -Append
  exit 1
}

Get-ChildItem -LiteralPath $Folder -File | ForEach-Object {
  $p = $_.FullName
  $ext = $_.Extension.ToLowerInvariant()
  try {
    switch ($ext) {
      '.inf' {
        # Sürücü INF: pnputil ile ekle/kur
        "pnputil add-driver: $p" | Out-File $Log -Append
        Start-Process -FilePath pnputil.exe -ArgumentList @('/add-driver', "`"$p`"", '/install') -Wait -WindowStyle Hidden
      }
      '.msi' {
        # MSI kurulumları sessiz (gerekirse parametreyi değiştir)
        "msiexec install: $p" | Out-File $Log -Append
        Start-Process -FilePath msiexec.exe -ArgumentList @('/i', "`"$p`"", '/qn', '/norestart') -Wait -WindowStyle Hidden
      }
      '.ps1' {
        "powershell run: $p" | Out-File $Log -Append
        Start-Process -FilePath powershell.exe -ArgumentList @('-NoProfile','-ExecutionPolicy','Bypass','-File', "`"$p`"") -Wait -WindowStyle Hidden
      }
      '.bat' { "bat run: $p" | Out-File $Log -Append; Start-Process -FilePath $p -Wait -WindowStyle Hidden }
      '.cmd' { "cmd run: $p" | Out-File $Log -Append; Start-Process -FilePath $p -Wait -WindowStyle Hidden }
      default {
        # Genel .exe vs.
        "exec run: $p" | Out-File $Log -Append
        Start-Process -FilePath $p -Wait
      }
    }
  }
  catch {
    "ERROR running $p : $($_.Exception.Message)" | Out-File $Log -Append
  }
}
'@ | Set-Content -Path $Script -Encoding UTF8

# Görev zaten varsa sil ve yeniden oluştur (idempotent)
if (Get-ScheduledTask -TaskName $TaskName -ErrorAction SilentlyContinue) {
  Unregister-ScheduledTask -TaskName $TaskName -Confirm:$false
}

# Zamanlanmış görev: Startup'ta SYSTEM olarak, en yüksek yetkiyle
$Action    = New-ScheduledTaskAction  -Execute 'powershell.exe' `
              -Argument "-NoProfile -ExecutionPolicy Bypass -File `"$Script`""
$Trigger   = New-ScheduledTaskTrigger -AtStartup
$Principal = New-ScheduledTaskPrincipal -UserId 'SYSTEM' -RunLevel Highest

Register-ScheduledTask -TaskName $TaskName -Action $Action -Trigger $Trigger -Principal $Principal | Out-Null

Write-Host "Hazır! Betik: $Script"
Write-Host "Görev oluşturuldu: $TaskName (Startup, SYSTEM)."
Write-Host "Log dosyası: C:\scripts\run-driver.log"
