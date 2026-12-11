# mirotalk-audio

One microphone, **MiroTalk-Mic**, that is the headset mic plus whatever is playing on **Desktop**.

Connect the headset, then:

```sh
./install
```

In Brave, choose **MiroTalk-Mic** before you join. Your voice goes out at full volume. App audio in the call is at 60%. What you hear in the headphones stays full. The headphones stay in call mode, so they sound like a phone until you remove it.

```sh
./uninstall
```

A program you start after install is shared. A program that was already playing on the headphones stays there until you set its output to **Desktop** in `pavucontrol`. Brave is moved onto Desktop, so YouTube Music in Brave is shared, and so is the MiroTalk call in that same window.
