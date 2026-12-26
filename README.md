# homebrew-killport

A custom Homebrew tap for Killport, a command-line utility to easily terminate processes running on a specific port.

> [!IMPORTANT]
> This tap isn't updated anymore. Killport is now [part of Homebrew itself](https://formulae.brew.sh/formula/killport), so you don't need a tap to install it:
>
> ```sh
> brew install killport
> ```

## If you installed Killport from this tap

You still have version 0.9.1, and `brew upgrade` doesn't replace it. To switch to the current version, run:

```sh
brew uninstall killport
brew untap jkfran/killport
brew install killport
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
