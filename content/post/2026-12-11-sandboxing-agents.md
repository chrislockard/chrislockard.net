---
title: "Sandboxing Agents"
date: "2026-12-11T10:45:00-05:00"
url: "posts/sandboxing-agents-with-nono"
categories:
- Cyber
tags:
- AI
- Sandbox
type: post
author: ""
postTheme: "" # accent comes from the category; set to override
showToc: false
TocOpen: false
draft: false
hidemeta: false
comments: false
description: "I've been using agents unprotected for too long. Today, that changed with nono."
disableHLJS: true # to disable highlightjs
disableShare: false
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: true
UseHugoToc: true
cover:
    image: "/images/2026/12-11-1.jpeg"
    alt: "Robot playing happily in a sandbox"
    caption: "Robot playing happily in a sandbox"
    relative: false
    hidden: true
---

Two years ago, I bought a laptop specifically to explore [local
LLMs][ollamapost]. I've spent 2026 learning [agents, harnesses, and
models][agenticos]. I used them to [solve real problems][newpost], big and
small, at work and at home. They've helped me write and [customize
software][nyn].

It wasn't until today that I really thought about the threat model for my
agents: they run on my primary computing device with the same privileges I
have. [xkcd points out][xkcd] how this can be riskier than system-level
privileges.

This should stop! (I'm also ashamed it took so long to sink in; my form of AI
psychosis is I trust it too easily because of the utility it provides)

## My Options

1. Dedicated hardware
2. VM
3. Container
4. Agent/Harness restrictions
5. ???

Option 1 is out: I don't have spare hardware to dedicate to local LLMs, and I'm
not buying more until NAND prices come back down.

Options 2 and 3 are out: The device I purchased didn't have the resources I'd
have liked for exploring local LLMs freely. Unified memory is at a *premium*.
Therefore, [I am hyperfocused on using my system as efficiently as
possible][resources].

{{< callout title="Apple's containerization" emoji="ℹ️" collapsed="true" >}}
  Apple released
  [Container](https://github.com/apple/container)
  with macOS 26. If my chosen solution (below) doesn't work out, this will be
  the next route I take.
{{< /callout >}}

Option 4 is what I'm moving away from! So that leaves...

**The Mystery Option**

OS-level sandboxing was my solution. [macOS has a native sandbox][macsandbox];
as I looked into it, I came across [**nono**][nono].

## Say Yes to nono

nono markets itself as "a complete agent runtime security tool" (which is how I
found it), but I was pleased to learn it acts as a general wrapper for the
underlying OS's sandbox. It applies rules, contained in profiles, to allow or
deny app actions. It offers default profiles for popular apps, which saves a lot
of setup.

**Perfect.**

### Install and Initialize

Simple as `brew install nono` followed by `nono setup`.

### Profiles and Configuration

[Pi][Pi] is my current favorite harness, and it happens to be the leading
example in nono's docs. Using its profile is a single command:

`nono run --profile nolabs-ai/pi -- pi`

This reads from the remote _registry.nono.sh_ registry and writes the config in
the local _~/.config/nono/profiles/pi.json_ profile. (`nono run --profile
nolabs-ai/claude -- claude` for Claude). Future runs can use the local profile
with `nono run --profile pi -- pi` (for Pi. `ls ~/.config/nono/profiles/` for
the rest.

nono will prompt you about the current working directory (a nice default I'm not
changing!) and then ask for consent to auto-discover Pi's configuration.

{{< callout title="Guarding the sandbox with shell functions" emoji="ℹ️" collapsed="true" >}}
  Listen, I started using agent sandboxing to protect myself. I don't want a
  stray prompt injection to nullify the sandbox's own configuration.

  I recommend a similar approach via these Fish shell functions to protect `pi`
  and `claude`:

  **~/.config/fish/functions/pi.fish**
  ```fish
  function pi --description 'pi inside the nono sandbox (ppi runs it unsandboxed)'
      # The agent can write to the folder it starts in, so refuse any folder
      # that holds, or sits inside, the sandbox profiles or fish config.
      set -l here (string trim --right --chars=/ -- (pwd -P))
      for guarded in (path resolve ~/.config/nono ~/.config/nono/profiles ~/.config/fish)
          if string match -q -- "$here/*" "$guarded/"; or string match -q -- "$guarded/*" "$here/"
              echo "pi: not starting here, the sandbox could modify $guarded" >&2
              echo "pi: cd to a project folder, or use ppi to run unsandboxed" >&2
              return 1
          end
      end

      command nono run --profile pi --allow-cwd -- pi $argv
  end
  ```

  **~/.config/fish/functions/pi-nosbx.fish**

  ```fish
  function pi-nosbx --wraps=pi --description 'pi without the nono sandbox'
      command pi $argv
  end
  ```
  
  **~/.config/fish/functions/claude.fish**

  ```fish
  function claude --description 'claude inside the nono sandbox (claude-nosbx runs it unsandboxed)'
      # The agent can write to the folder it starts in, so refuse any folder
      # that holds, or sits inside, the sandbox profiles or fish config.
      set -l here (string trim --right --chars=/ -- (pwd -P))
      for guarded in (path resolve ~/.config/nono ~/.config/nono/profiles ~/.config/fish)
          if string match -q -- "$here/*" "$guarded/"; or string match -q -- "$guarded/*" "$here/"
              echo "claude: not starting here, the sandbox could modify $guarded" >&2
              echo "claude: cd to a project folder, or use claude-nosbx to run unsandboxed" >&2
              return 1
          end
      end

      command nono run --profile claude --allow-cwd -- claude $argv
      set -l code $status
      if test $code -ne 0
          echo "claude: exited with status $code. If the sandbox caused it, use claude-nosbx to run unsandboxed" >&2
      end
      return $code
  end
  ```

  This safeguards the sandbox with a minimal amount of friction.
{{< /callout >}}

## Usage

With the nono wrapper baked into a shell function, Pi Claude remain `pi` and
`claude`.

After an agent session, nono will prompt you to act on files or directories
the agent touched. `grant` allows, `suppress` prevents, and `skip` defers the
agent's access to the indicated resource.

nono is easy enough that I spent the morning installing and configuring it, and
still had time to write about it! You're 45 minutes away from sandboxing your
agents, too.

[ollamapost]: {{% relref "post/2025-08-15-ollama-vs-lmstudio.md" %}}
[agenticos]: {{% relref "post/2026-08-20-agentic-os-local-llm-macos.md" %}}
[newpost]: {{% relref "post/2026-09-06-testing-new-post-workflow.md" %}}
[nyn]: {{% relref "post/2026-11-21-nyn-download-celebration.md" %}}
[resources]: {{% relref "post/2026-04-13-gemma4-localllm.md" %}}
[xkcd]: https://xkcd.com/1200/
[macsandbox]: https://developer.apple.com/documentation/xcode/configuring-the-macos-app-sandbox
[nono]: https://github.com/nolabs-ai/nono
[Pi]: https://pi.dev/
