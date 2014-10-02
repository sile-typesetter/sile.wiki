# The SILE FAQ

## Questions about SILE

* What does this give me that I don't have with TeX?

The first thing that should be said is that if TeX works for you, use TeX. I don't see the need to take over the world. TeX has a lot of benefits including decades of work, community building and the CTAN code repository. TeX is great. I use TeX.

But there are some things where TeX doesn't do what you want, and since SILE is written in an interpreted language, it gives you the ability to make substantial changes to the underlying typesetting algorithms. For document class and package authors, it also gives you the ability to write your class and formatting code in a high-level language, instead of grubbing around in TeX's macro language.

If you've never had to write a LaTeX package yourself, you probably won't find SILE interesting. And that's OK.

* But I can do those things with LuaTeX, right?

To a certain degree, yes, but whereas LuaTeX provides you with certain hooks to interact with certain parts of the system, the whole of the SILE typesetter is written in Lua and so can be interacted with. As an example, typesetting on a grid in TeX is a hard problem (ConTeXt solves some of it reasonably well, but will not give you flowed frame support) but it is a very simple package to implement in SILE.

The other compelling two features of SILE are its support for complex frame-based layouts - you can change how a page is laid out on the fly, creating columns, frames, insertions and so on - and the decoupling of the input format from the typesetting process; (you can't read TeX files without processing the macros) the practical effect of which is that you can feed SILE XML files and it will process them.

* Does it support mathematics?

Not yet. I understand that mathematics is important in scientific typesetting, but SILE is targeting a particular niche in the humanities. That said, it's not impossible, and it should not be difficult for someone to port MathJax from Javascript to Lua and implement mathematical typesetting as an add-on package.

## Questions about Installing SILE

* I get the error `Error: No results matching query were found.` when installing Cassowary

The Cassowary rock is hosted on the "moonrocks" luarocks server, which is the default repository for versions of luarocks >= 2.2.0. If you're not running luarocks 2.2.0, then please upgrade. You should then be able to install cassowary. If that's not possible for you, then do this:

    luarocks install https://rocks.moonscript.org/manifests/simoncozens/cassowary-1.0-1.rockspec

## Comments about ugly output

* Urgh! The output looks terrible on Linux!

Yes, it does. This is because of a problem with the Pango Shaper. Please see issue #8. I'm working on it, and it will be resolved when SILE moves from Pango/Cairo to Harfbuzz/libtexpdf.

* Urgh! The space between lines is inconsistent!

Yes; I bet you never noticed that TeX does this too. Spacing between lines is governed by the descenders in the upper line, the value of the `baselineskip` and `lineskip` parameters, and the stretch value of the `parskip` parameter. If you want consistent interline spacing, you could set `parskip`'s stretch component to zero; you could also try turning on grid typesetting.