# Apache Cheatsheet

## Important File Locations
- Website files: `/var/www/xandrianc.com/html`
- Site config: `/etc/apache2/sites-available/xandrianc.com.conf`
- SSL config: `/etc/apache2/sites-available/xandrianc.com-le-ssl.conf`
- Logs:
  - Error log: `/var/log/apache2/xandrianc.com-error.log`
  - Access log: `/var/log/apache2/xandrianc.com-access.log`

## Useful Commands
```bash
# Check config syntax
sudo apache2ctl -t

# Reload Apache (after config or vhost changes)
sudo systemctl reload apache2

# Restart Apache (hard restart if reload isn't enough)
sudo systemctl restart apache2

# Check status
systemctl status apache2


Enabling / Disabling Sites
sudo a2ensite xandrianc.com.conf
sudo a2ensite xandrianc.com-le-ssl.conf
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
