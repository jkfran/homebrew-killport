# homebrew-killport

A custom Homebrew tap for Killport, a command-line utility to easily terminate processes running on a specific port.

> [!IMPORTANT]
> This tap isn't updated anymore. Killport is now [part of Homebrew itself](https://formulae.brew.sh/formula/killport), so you don't need a tap to install it:
>
> ```sh
> brew install killport
> ```
>
> If you have an Intel Mac or an older version of macOS, use the [install script](https://github.com/jkfran/killport#shell-script) instead. Homebrew has no ready-made packages for these Macs anymore and would first compile many other programs, which can take hours.

## If you installed Killport from this tap

You still have version 0.9.1, and `brew upgrade` doesn't replace it. Remove it and the tap, then install the current version as described above:

```sh
brew uninstall killport
brew untap jkfran/killport
```

## Usage

After installing Killport, you can use it by running:

```sh
killport <port>
```

Replace `<port>` with the port number you want to free up by terminating any processes running on it.

See the [killport repo](https://github.com/jkfran/killport) for more info.

## License

This project is licensed under the [MIT License](LICENSE).
