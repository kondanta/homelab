# NUT server (dns Pi, 10.1.20.52)

CyberPower CP1600EPFCLCD on USB. Server only: `nut-monitor` is disabled and there are no
`upsd.users`, so nothing shuts down yet. Clients can read anonymously on tcp/3493.

## Apply (as root)

```bash
apt-get install -y nut
sed -i 's/^MODE=.*/MODE=netserver/' /etc/nut/nut.conf
cat >> /etc/nut/ups.conf <<'EOF'

[cyberpower]
  driver = usbhid-ups
  port = auto
  vendorid = 0764
  productid = 0601
  desc = "CyberPower CP1600EPFCLCD"
EOF
echo "LISTEN 0.0.0.0 3493" >> /etc/nut/upsd.conf
systemctl disable --now nut-monitor
udevadm control --reload && udevadm trigger --subsystem-match=usb --action=add
systemctl restart nut-driver-enumerator nut-server
```

## Verify

```bash
upsc cyberpower@10.1.20.52   # ups.status: OL
```
