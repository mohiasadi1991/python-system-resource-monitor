import os
import platform
import shutil
import time
from datetime import datetime

def get_cpu_usage():
    if hasattr(os, "getloadavg"):
        load = os.getloadavg()[0]
        return round(load, 2)

    return None

def get_memory_info():
    if os.name == "nt":
        try:
            import ctypes

            class MEMORYSTATUSEX(ctypes.Structure):
                _fields_ = [
                    ("dwLength", ctypes.c_ulong),
                    ("dwMemoryLoad", ctypes.c_ulong),
                    ("ullTotalPhys", ctypes.c_ulonglong),
                    ("ullAvailPhys", ctypes.c_ulonglong),
                    ("ullTotalPageFile", ctypes.c_ulonglong),
                    ("ullAvailPageFile", ctypes.c_ulonglong),
                    ("ullTotalVirtual", ctypes.c_ulonglong),
                    ("ullAvailVirtual", ctypes.c_ulonglong),
                    ("ullAvailExtendedVirtual", ctypes.c_ulonglong),
                ]

            memory = MEMORYSTATUSEX()
            memory.dwLength = ctypes.sizeof(memory)

            if ctypes.windll.kernel32.GlobalMemoryStatusEx(
                ctypes.byref(memory)
            ):
                total = memory.ullTotalPhys
                available = memory.ullAvailPhys
                return total, available
        except (AttributeError, OSError):
            pass

    elif os.path.exists("/proc/meminfo"):
        values = {}

        with open("/proc/meminfo", encoding="utf-8") as file:
            for line in file:
                parts = line.split()
                if len(parts) >= 2:
                    values[parts[0].rstrip(":")] = int(parts[1]) * 1024

        total = values.get("MemTotal", 0)
        available = values.get("MemAvailable", 0)

        if total:
            return total, available

    return None

def format_bytes(size):
    for unit in ["B", "KB", "MB", "GB", "TB"]:
        if size < 1024:
            return f"{size:.2f} {unit}"
        size /= 1024
    return f"{size:.2f} PB"

def show_dashboard():
    print("\n" + "=" * 45)
    print("        SYSTEM RESOURCE MONITOR")
    print("=" * 45)

    print(f"Date: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
    print(f"System: {platform.system()}")
    print(f"Machine: {platform.machine()}")
    print(f"Processor: {platform.processor() or 'Unknown'}")
    print(f"CPU cores: {os.cpu_count() or 'Unknown'}")

    print("\n--- CPU INFORMATION ---")
    cpu = get_cpu_usage()

    if cpu is not None:
        print(f"1-minute load average: {cpu}")
        print("(This is a load average, not CPU percentage.)")
    else:
        print("Load average is unavailable on this system.")

    print("\n--- MEMORY INFORMATION ---")
    memory = get_memory_info()

    if memory:
        total, available = memory
        used = total - available
        percent = used / total * 100

        print(f"Total: {format_bytes(total)}")
        print(f"Used: {format_bytes(used)}")
        print(f"Available: {format_bytes(available)}")
        print(f"Usage: {percent:.1f}%")
    else:
        print("Memory information is unavailable.")

    print("\n--- DISK INFORMATION ---")

    root = os.path.abspath(os.sep)

    try:
        disk = shutil.disk_usage(root)
        print(f"Total: {format_bytes(disk.total)}")
        print(f"Used: {format_bytes(disk.used)}")
        print(f"Free: {format_bytes(disk.free)}")
        print(f"Usage: {disk.used / disk.total * 100:.1f}%")
    except OSError as error:
        print(f"Could not read disk information: {error}")

    print("=" * 45)

def main():
    while True:
        print("\n1. Show system dashboard")
        print("2. Refresh every 5 seconds")
        print("3. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            show_dashboard()

        elif choice == "2":
            try:
                print("Press Ctrl+C to stop refreshing.")
                while True:
                    show_dashboard()
                    time.sleep(5)
            except KeyboardInterrupt:
                print("\nMonitoring stopped.")

        elif choice == "3":
            print("Goodbye!")
            break

        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
