<p align="center"><img src="pictures/icon.png" width="112" alt="The Sprokkel icon"></p>

<h1 align="center">Sprokkel</h1>

<p align="center"><strong>Collects the pictures of a website, one careful page at a time.</strong><br>
A native app for the Mac. This is a beta.</p>

<p align="center"><a href="#download">Download</a> · <a href="#a-look-inside">A look inside</a> · <a href="#careful-with-websites">Careful with websites</a> · <a href="#what-stays-on-your-mac">Privacy</a> · <a href="#good-to-know">Good to know</a></p>

![A project in Sprokkel: the collected pictures in the middle, the settings of the project on the right](pictures/collection.webp)

You found a gallery you want to keep, spread over dozens of pages, with a small picture that leads to a page that leads to the real one. Give Sprokkel the address. It follows the links, takes the full-size files and puts them in a folder.

Come back a month later and press Update. Sprokkel gets what is new and leaves the rest alone.

## What you can do with it

- **See first, then download.** A preview reads a few pages and shows what the project would collect.
- **Get the original.** Sprokkel follows small pictures to the large ones and skips files it already has, also when they have another name.
- **Choose what counts.** Set limits for type, size, dimensions, addresses and how far to follow links.
- **Stop at any time.** A project goes on where it was, also after a crash, a lost connection or a restart.
- **Log in when a site asks for it.** Each project has its own small browser. Log in there and hand the session to the project.
- **Keep it up to date.** Update a project by hand, on a schedule, or from Shortcuts.
- **Know why.** When a project finds little, Sprokkel says what was in the way and, where it can, offers the change that helps.
- **Teach it a site.** Rules tell Sprokkel how a site works. It comes with rules for WordPress, Mastodon, Discourse, phpBB, XenForo and common image boards, and you can make your own.
- **Bring your projects along.** Sprokkel imports projects from Extreme Picture Finder.

It takes pictures unless you ask for more. Videos and sound files are a setting away.

## A look inside

| See what a project would collect | Log in and look around |
| --- | --- |
| ![The preview of a new project, with the first files it found](pictures/preview.webp) | ![The Site Browser with a page of pictures](pictures/browser.webp) |

The website and the drawings in these pictures were made for this page.

## Careful with websites

- **It asks calmly.** Two connections per site and a pause between requests, unless you change that. When a site says it is busy, Sprokkel waits.
- **It follows robots.txt.** In that file a site says what programs should leave alone. You can turn this off per project. That is your own decision and responsibility.
- **It says who it is.** Sites see the name Sprokkel, unless you choose another identity or use a session from its browser.

Pictures on a website usually belong to someone. Download only what you may, and respect the makers, the people in the pictures and the rules of the site.

## What stays on your Mac

- **Everything.** There is no account, no server and no tracking, and the maker of Sprokkel never sees what you collect.
- **It only visits the sites in your projects** and the ones you open in its browser. It does not even look for new versions.
- **Passwords go in your Keychain.** The sessions of sites are encrypted in the library with a key from your Keychain.
- **One exception, only when you ask for it.** Sprokkel can draft a rule with Apple's model on your Mac, and nothing leaves it. If you choose Claude for that instead, with your own key, the page's address, its title and a list of its images and links go to Anthropic.

## Download

You need a Mac with Apple silicon and macOS 26 or later.

**[Download the newest version](../../releases/latest)**

1. Open [Releases](../../releases) and download `Sprokkel-…-macOS.zip` of the newest version.
2. Open the ZIP and move *Sprokkel* to your *Applications* folder.
3. Open Sprokkel, choose **New Project** and give it the address of a page with pictures.

Or install it with [Homebrew](https://brew.sh):

```sh
brew install --cask cyberdeliaAI/apps/sprokkel
```

Every version published here is signed with a Developer ID and checked by Apple.

### Updates

Sprokkel does not look for new versions by itself. Look here now and then, choose **Watch → Custom → Releases** at the top of this page, or use `brew upgrade`. Your projects stay where they are.

## Good to know

- **This is a beta.** Keep a copy of files you cannot miss, and please [tell what goes wrong](../../issues). Leave out passwords and addresses you would rather keep to yourself: everyone can read it there.
- It does not work on every site. Some sites refuse programs, ask for proof that you are a person, or hide their files. Sprokkel does not try to get around that.
- It does not download protected video.
- The app is in English.
- It is used and tested most on macOS 27.

*Sprokkelen* is Dutch for gathering things here and there, bit by bit, like wood in a forest.

## License

Sprokkel is free to use, at home and at work, on as many Macs as you like. It is not open source: please do not sell it, change it or offer it for download elsewhere. The complete terms are in [License.txt](License.txt).

Sprokkel contains one part made by others. [Third-Party Notices.txt](<Third-Party Notices.txt>) names it, with its license. Its source form is in [sources](sources).
