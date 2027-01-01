# TorqueLogic® Home

A home screen app for the centre display of Volvo cars with Sensus (IHU 3.2). It is free.

![The app: small view, car, trip, photos and settings](images/preview.png)

In an S90, with the owner's own photos (app set to German):

![Four photos of the centre display in a Volvo S90, each showing another photo of the car behind the clock](images/in-the-car.jpg)

- **Car:** doors, windows, sunroof, tailgate, range and fuel use at a glance
- **Trip:** a map of how far your range takes you, this trip, and the fuel used over the last 20 km
- **Photos:** a clock on top of your own photos. Scan the QR code in the car and send up to six photos from your phone
- English and German, with a clock you can set for your time zone

The app only reads what the car tells its apps. It does not change any setting of the car.

## Install

You need [Homebrew](https://github.com/aaayd/SPAppstore) (spappstore) on your car's display.

1. In Homebrew, open **Repositories** and tap **Add repository**.
2. Type `MaxTQL/torquelogic-home` and tap **Add**.
3. On the **Apps** tab, choose **TorqueLogic Home** and tap **Install**.

Do this while parked. To remove the app, open **Installed** in Homebrew and tap **Uninstall**.

If the app only shows a loading circle after the install, hold the button below the display until the screen restarts, wait a minute, then open it again.

Language and clock: **Trip**, then the gear at the top right. The gear and **My photos** are hidden while you drive.

## Good to know

- This is an early version. It was tested in an S90 with IHU 3.2. Reports from other models are welcome.
- The drawing shows a sedan, in SUVs and estates too.
- Distances are in kilometres. If your car is set to miles, the range shows a dash.
- The clock changes to summer time on the European dates.

## Privacy

- Your position is only used in the car, for the map. It is not stored in the log and never sent.
- The app goes online only while **My photos** is open. The photos are kept on torquelogic.de until your car has fetched them, and can no longer be retrieved after 15 minutes at the latest. Details (in German): [torquelogic.de/datenschutz.php#home](https://torquelogic.de/datenschutz.php#home)
- You can also bring photos on a USB stick, without going online: [torquelogic.de/home](https://torquelogic.de/home)
- If a USB stick is plugged in, the app writes its log to it (`TorqueLogic-Home.log`). It holds technical values such as doors, range and fuel use, but no position and no vehicle number.

## Help

Send the log from the stick and the model and year of your car to info@torquelogic.de, or open an issue here.

## Kurz auf Deutsch

TorqueLogic® Home ist eine kostenlose App für das Mitteldisplay von Volvos mit Sensus (IHU 3.2): Auto auf einen Blick, Reichweitenkarte, Fahrt und eigene Fotos vom Handy. Installieren Sie sie in Homebrew unter **Repositories > Add repository** mit `MaxTQL/torquelogic-home`. Die Sprache stellen Sie in der App unter **Trip** über das Zahnrad oben rechts um.

## Rights

© 2026 TorqueLogic®, [torquelogic.de](https://torquelogic.de). You may use the app free of charge, at your own risk and without warranty. The TorqueLogic® name and logo may not be used for other products. Parts by other people keep their own licences, see [THIRD-PARTY.md](THIRD-PARTY.md).

This is an independent project. It is not made, checked or supported by Volvo Cars.
