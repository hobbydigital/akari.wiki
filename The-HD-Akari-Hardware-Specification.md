Building an Akari clone is as easy as Kano. You just need a few readily available parts:

- Board: **RaspberryPi 3 Model B+**
- Display: **One IPS 1920×1080, 60Hz Monitor**
- Keyboard: **Any High Quality ANSI US Keyboard**
- Storage: **An Offical NOOBS SD Card or a Substantially Similar Device**
- Gamepad: **One to Four, Ideally Matching, 8BitDo SN30 or SF30 Pro Controllers**
- Pointer: **Currently Unsupported**
- Audio: **Stereo**


## The Main Board

The Akari is based exclusively on [the RaspberryPi 3 Model B+][1], so you will need that exact model.

[1]: https://www.raspberrypi.org/magpi/raspberry-pi-3bplus-specs-benchmarks


## The Monitor

Any 1920×1080 monitor (not television) that the owner enjoys coding and gaming on will work. An IPS (or PLS) panel is highly preferable, and is required for proper compliance with the spec.

The terminal uses characters that are 12px wide and 24px tall, which gives us 160 columns and 44 rows.


## The Keyboard

The keyboard is primarily used for editing code, which is primarily written using the ASCII character set. ANSI US keyboards are optimized for editing ASCII, and supporting other keyboard layouts greatly complicates things for everyone, so we opted to standardize the layout.

A good mechanical keyboard is recommended, but anything the owner enjoys using is fine.


## The Gamepad Standard

Adopting the 8BitDo SN30 Pro and SF30 Pro controllers effectively gives the Akari its own standardized gamepads, with a ton of interesting features, that work out the box.

Supporting every commonplace controller would forever complicate software development, documentation and support for the whole community. So, while other controllers can be made to work, the community assumes your pads have the same layout, legends and features as their pads do.


## Mouses and Touchpads

When Raylib is used without X11, it does not support mouses. Apex is otherwise terminal based, so the current plan is to just use gamepads (or the keyboard) for playing games, and not support mouses at all. This decision may change.


## Storage

The performance of SD cards is complex and variable, and the 3B+ is able to boot from USB or the network (without an SD card), which are features we would like to support, complicating the specifics still further. Supporting the official NOOBS SD Card is also important.

Developers are generally pessimistic about IO performance, so we can afford to be pretty flexible with the storage specification. Ultimately, we simply required some form of storage that does not perform substantially worse than the official NOOBS SD Card.


## Stereo Audio

The user will need some way to render stereo audio, but we do not need to specify how exactly. A good stereo amp and a pair of loudspeakers is highly recommended.

## Notes

- GPIO is an important feature of the Akari system, and it is imperative that clones are designed to provide their owners with ready access to the GPIO header.
- The hardware can be expanded (not upgraded) with HATs and other external electronics (via any available interface), without invalidating compliance.
- The spec is only intended to provide a common platform. Owners are naturally free to use their hardware any way they wish. We only ask that they try to avoid fragmentating the community.
