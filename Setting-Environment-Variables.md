## Windows

This guide is for Windows 10 but probably applies to earlier versions, or at the very least the process will be very similar.

1. Press the Windows key, then start typing "environment". You should see an option appear called "Edit environment variables for your account".

![1](https://i.imgur.com/R5IBvZo.png)

2. In the "User variables for X" section, click "New".

![2](https://i.imgur.com/2VM0vYm.png)

3. In the "Variable name" box, enter `OSU_ROOT` (or something else if you're trying to set a different variable). In the "Variable value" box, enter the path to your osu! installation. Then, press "OK".

![3](https://i.imgur.com/iT5FpBt.png)

4. Press "OK" to save your changes.

![4](https://i.imgur.com/hyzCcBp.png)

## MacOS/Linux

1. Add the following line to `/home/$USER/.bashrc`:

```sh
export OSU_ROOT=/path/to/your/install
```

If you use a shell other than Bash, you'll need to add this to a different file, but at that point it's quite likely that you already know how to set environment variables.