# 3D Organizer

A Flask and SQLite workspace for 3D-printing materials, printers, models, orders, spending, and yearly sales. The app listens on all network interfaces at port 5005.

## Raspberry Pi

Install Python 3 and the `python3-venv` package, then run:

```sh
chmod +x start.sh
./start.sh
```

Open `http://<pi-address>:5005` from a device on the same network. Allow TCP port 5010 through the Pi firewall if one is enabled. To keep it available after reboot, run it as a systemd service. Set a private `SECRET_KEY` environment variable before exposing the app beyond a trusted local network.

There is currently no login screen. Keep the service on a trusted private network and do not forward its port to the public internet; orders include customer addresses and financial records.

The database and uploaded model images are stored in `data/`. Back up that folder regularly.

The dashboard compares income (excluding shipping) with recorded expenses for the current year and each year in the overview. Statistics use the selected date range: daily bars count orders, with exact daily values available on hover or in each month's expandable table. The platform chart groups income by platform and keeps each platform's color across years and date ranges; the expense chart groups recorded expenses by category. Each month's daily bars use their own scale.

In statistics, profit after order costs is shown separately. The period result is income minus recorded expenses; order costs are not deducted a second time.

Invoice settings provide separate optional company and name fields. Existing entries in the former combined name/company field remain in the name field and can be moved to the company field if desired.

## Windows

Run `start.bat`; it creates a virtual environment, installs requirements, and starts the LAN-accessible server.
