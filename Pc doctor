#!/usr/bin/env python3
"""
PC Doctor - GUI app to detect and fix common Windows software problems.
Build into a standalone .exe with PyInstaller (see build.bat).
"""

import os
import sys
import shutil
import platform
import subprocess
import tempfile
import threading
import ctypes
import psutil
import tkinter as tk
from tkinter import ttk, messagebox


# ---------------- ADMIN ELEVATION ----------------
def is_admin():
    try:
        return ctypes.windll.shell32.IsUserAnAdmin()
    except Exception:
        return False


def run_as_admin():
    """Relaunch the program with admin rights."""
    ctypes.windll.shell32.ShellExecuteW(
        None, "runas", sys.executable, " ".join(sys.argv), None, 1)


# ---------------- DIAGNOSTIC ENGINE ----------------
class Issue:
    def __init__(self, name, severity, detail, fixer=None):
        self.name = name
        self.severity = severity      # low / medium / high
        self.detail = detail
        self.fixer = fixer


class PCDoctor:
    def __init__(self):
        self.issues = []
        self.os = platform.system()

    def diagnose(self, log):
        self.issues = []
        steps = [
            ("Checking CPU usage...", self.check_cpu),
            ("Checking memory...", self.check_memory),
            ("Checking disk space...", self.check_disk),
            ("Scanning temp files...", self.check_temp_files),
            ("Counting processes...", self.check_startup),
            ("Testing network...", self.check_network),
        ]
        for msg, fn in steps:
            log(msg)
            try:
                fn()
            except Exception as e:
                log(f"   (skipped: {e})")
        return self.issues

    def check_cpu(self):
        usage = psutil.cpu_percent(interval=1)
        if usage > 85:
            self.issues.append(Issue(
                "High CPU usage", "high",
                f"CPU at {usage}%. Top: {self._top('cpu_percent')}",
                fixer=lambda: self._kill_top('cpu_percent')))

    def check_memory(self):
        mem = psutil.virtual_memory()
        if mem.percent > 85:
            self.issues.append(Issue(
                "High memory usage", "high",
                f"RAM at {mem.percent}%. Top: {self._top('memory_percent')}",
                fixer=lambda: self._kill_top('memory_percent')))

    def check_disk(self):
        for part in psutil.disk_partitions():
            try:
                u = psutil.disk_usage(part.mountpoint)
            except (PermissionError, OSError):
                continue
            if u.percent > 90:
                self.issues.append(Issue(
                    f"Low disk space ({part.device})", "medium",
                    f"{part.mountpoint} is {u.percent}% full",
                    fixer=self.clear_temp))

    def check_temp_files(self):
        size = self._temp_size()
        if size > 500 * 1024 * 1024:
            self.issues.append(Issue(
                "Temp file bloat", "low",
                f"{size/1024/1024:.0f} MB of temp files found",
                fixer=self.clear_temp))

    def check_startup(self):
        count = len(psutil.pids())
        if count > 250:
            self.issues.append(Issue(
                "Too many processes", "medium",
                f"{count} processes running — may slow performance"))

    def check_network(self):
        flag = "-n" if self.os == "Windows" else "-c"
        try:
            subprocess.run(["ping", flag, "1", "8.8.8.8"],
                           capture_output=True, timeout=5, check=True)
        except Exception:
            self.issues.append(Issue(
                "No internet connectivity", "high",
                "Cannot reach 8.8.8.8",
                fixer=self.flush_dns))

    # ---- fixes ----
    def clear_temp(self):
        tmp, cleared = tempfile.gettempdir(), 0
        for name in os.listdir(tmp):
            path = os.path.join(tmp, name)
            try:
                if os.path.isfile(path) or os.path.islink(path):
                    cleared += os.path.getsize(path)
                    os.remove(path)
                elif os.path.isdir(path):
                    shutil.rmtree(path, ignore_errors=True)
            except Exception:
                pass
        return True, f"Cleared ~{cleared/1024/1024:.0f} MB temp files"

    def flush_dns(self):
        try:
            subprocess.run(["ipconfig", "/flushdns"], check=True,
                           creationflags=0x08000000)  # no console window
            return True, "DNS cache flushed"
        except Exception as e:
            return False, f"Failed: {e}"

    # ---- helpers ----
    def _top(self, metric):
        procs = []
        for p in psutil.process_iter(['name', metric]):
            try:
                procs.append((p.info['name'], p.info[metric] or 0))
            except Exception:
                pass
        procs.sort(key=lambda x: x[1], reverse=True)
        return f"{procs[0][0]} ({procs[0][1]:.0f})" if procs else "unknown"

    def _kill_top(self, metric):
        try:
            best, val = None, -1
            for p in psutil.process_iter([metric]):
                v = p.info[metric] or 0
                if v > val:
                    best, val = p, v
            name = best.name()
            best.terminate()
            return True, f"Stopped: {name}"
        except Exception as e:
            return False, f"Failed: {e}"

    def _temp_size(self):
        total, tmp = 0, tempfile.gettempdir()
        for root, _, files in os.walk(tmp):
            for f in files:
                try:
                    total += os.path.getsize(os.path.join(root, f))
                except Exception:
                    pass
        return total

    def health_score(self):
        pen = {'low': 5, 'medium': 15, 'high': 30}
        return max(100 - sum(pen[i.severity] for i in self.issues), 0)


# ---------------- GUI ----------------
class App(tk.Tk):
    BG = "#0f1720"; CARD = "#1b2733"; FG = "#e6edf3"; ACCENT = "#2dd4bf"

    def __init__(self):
        super().__init__()
        self.doc = PCDoctor()
        self.title("PC Doctor")
        self.geometry("640x560")
        self.configure(bg=self.BG)
        self.resizable(False, False)
        self._build()

    def _build(self):
        tk.Label(self, text="🩺  PC Doctor", font=("Segoe UI", 22, "bold"),
                 bg=self.BG, fg=self.ACCENT).pack(pady=(18, 2))
        tk.Label(self, text="Detect & fix common PC software problems",
                 font=("Segoe UI", 10), bg=self.BG, fg="#9fb0c0").pack()

        self.score_lbl = tk.Label(self, text="Health: --",
                                   font=("Segoe UI", 14, "bold"),
                                   bg=self.BG, fg=self.FG)
        self.score_lbl.pack(pady=10)

        btns = tk.Frame(self, bg=self.BG); btns.pack()
        self.scan_btn = tk.Button(btns, text="🔍  Scan Now", width=16,
                                  font=("Segoe UI", 11, "bold"),
                                  bg=self.ACCENT, fg="#06222c",
                                  relief="flat", command=self.start_scan)
        self.scan_btn.grid(row=0, column=0, padx=6)
        self.fix_btn = tk.Button(btns, text="🛠  Fix All", width=16,
                                 font=("Segoe UI", 11, "bold"),
                                 bg="#3b82f6", fg="white", relief="flat",
                                 state="disabled", command=self.start_fix)
        self.fix_btn.grid(row=0, column=1, padx=6)

        self.txt = tk.Text(self, height=18, bg=self.CARD, fg=self.FG,
                           insertbackground=self.FG, relief="flat",
                           font=("Consolas", 10), padx=10, pady=10)
        self.txt.pack(fill="both", expand=True, padx=18, pady=14)
        self.log("Ready. Click 'Scan Now' to begin.\n")

    def log(self, msg):
        self.txt.insert("end", msg + "\n")
        self.txt.see("end")
        self.update_idletasks()

    def start_scan(self):
        self.scan_btn.config(state="disabled")
        self.fix_btn.config(state="disabled")
        self.txt.delete("1.0", "end")
        threading.Thread(target=self._scan, daemon=True).start()

    def _scan(self):
        issues = self.doc.diagnose(self.log)
        score = self.doc.health_score()
        self.score_lbl.config(text=f"Health: {score}/100")
        self.log("\n" + "=" * 40)
        if not issues:
            self.log("✅ No problems detected. PC is healthy!")
        else:
            for i, iss in enumerate(issues, 1):
                icon = {'low': '🟡', 'medium': '🟠', 'high': '🔴'}[iss.severity]
                self.log(f"{i}. {icon} {iss.name}\n   {iss.detail}")
            if any(i.fixer for i in issues):
                self.fix_btn.config(state="normal")
        self.scan_btn.config(state="normal")

    def start_fix(self):
        self.fix_btn.config(state="disabled")
        threading.Thread(target=self._fix, daemon=True).start()

    def _fix(self):
        self.log("\n🛠 Applying fixes...")
        for iss in self.doc.issues:
            if iss.fixer:
                ok, msg = iss.fixer()
                self.log(f"   {'✅' if ok else '❌'} {iss.name}: {msg}")
        self.log("Done. Re-scan to verify.")
        self.scan_btn.config(state="normal")


if __name__ == "__main__":
    if platform.system() == "Windows" and not is_admin():
        run_as_admin()      # relaunch with admin rights for full fixing
        sys.exit()
    App().mainloop()
