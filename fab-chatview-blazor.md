# 1) `Fab.razor` (reusable component)

**`Shared/Fab.razor`**

```razor
@inherits ComponentBase

<button class="fab @PositionClass @ExtraClass"
        @onclick="OnClick"
        @onkeydown="HandleKeyDown"
        aria-label="@AriaLabel"
        title="@Tooltip"
        type="button">
    @if (!string.IsNullOrWhiteSpace(IconSvg))
    {
        @((MarkupString)IconSvg)
    }
    else if (ChildContent is not null)
    {
        @ChildContent
    }
    else
    {
        <span>+</span>
    }

    @if (BadgeCount is not null)
    {
        <span class="fab-badge">@BadgeCount</span>
    }
</button>

@code {
    [Parameter] public EventCallback OnClick { get; set; }

    /// e.g., "bottom-right" | "bottom-left" | "top-right" | "top-left"
    [Parameter] public string Position { get; set; } = "bottom-right";

    /// Extra css classes for custom styling
    [Parameter] public string? ExtraClass { get; set; }

    /// Optional numeric badge
    [Parameter] public int? BadgeCount { get; set; }

    /// For accessibility/tooltip
    [Parameter] public string AriaLabel { get; set; } = "Action";

    [Parameter] public string? Tooltip { get; set; }

    /// Drop in raw SVG markup (preferred), or use ChildContent
    [Parameter] public string? IconSvg { get; set; }

    [Parameter] public RenderFragment? ChildContent { get; set; }

    private string PositionClass => Position switch
    {
        "top-left" => "fab--top-left",
        "top-right" => "fab--top-right",
        "bottom-left" => "fab--bottom-left",
        _ => "fab--bottom-right"
    };

    private async Task HandleKeyDown(KeyboardEventArgs e)
    {
        if (e.Key is "Enter" or " ")
        {
            await OnClick.InvokeAsync();
        }
    }
}
```

**`Shared/Fab.razor.css`**

```css
.fab {
  position: fixed;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  border: none;
  cursor: pointer;
  box-shadow: 0 6px 16px rgba(0,0,0,.25);
  background: var(--fab-bg, #6750A4);       /* tweakable via CSS vars */
  color: var(--fab-fg, #fff);
  outline: none;
  transition: transform .12s ease, box-shadow .12s ease, background .2s ease;
  z-index: 9999;
}

.fab svg, .fab span {
  width: 24px;
  height: 24px;
  line-height: 24px;
}

.fab:hover { transform: translateY(-1px); box-shadow: 0 10px 24px rgba(0,0,0,.28); }
.fab:active { transform: translateY(1px) scale(.98); }

.fab--bottom-right { right: 24px; bottom: 24px; }
.fab--bottom-left  { left:  24px; bottom: 24px; }
.fab--top-right    { right: 24px; top:    24px; }
.fab--top-left     { left:  24px; top:    24px; }

.fab-badge {
  position: absolute;
  top: -4px;
  right: -4px;
  min-width: 18px;
  height: 18px;
  padding: 0 4px;
  border-radius: 9px;
  background: #ff3b30;
  color: #fff;
  font-size: 11px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 2px 8px rgba(0,0,0,.25);
}
```

> Tip: You can theme it globally by adding in `wwwroot/css/app.css`:

```css
:root {
  --fab-bg: #0f62fe;   /* IBM Blue / pick your brand color */
  --fab-fg: #ffffff;
}
```

---

# 2) `ChatView.razor` (panel to toggle)

**`Shared/ChatView.razor`**

```razor
@if (Visible)
{
    <div class="chatview">
        <div class="chatview__header">
            <strong>Chat</strong>
            <button type="button" class="chatview__close" @onclick="OnCloseClicked" aria-label="Close chat">×</button>
        </div>

        <div class="chatview__body">
            @if (Messages?.Count == 0)
            {
                <div class="chatview__empty">Say hi 👋</div>
            }
            else
            {
                @foreach (var m in Messages!)
                {
                    <div class="chatview__msg">
                        <div class="chatview__msg-author">@m.Author</div>
                        <div class="chatview__msg-text">@m.Text</div>
                    </div>
                }
            }
        </div>

        <EditForm Model="@input" OnValidSubmit="Send">
            <DataAnnotationsValidator />
            <div class="chatview__input">
                <InputText @bind-Value="input.Text" class="form-control" placeholder="Type a message..." />
                <button type="submit" class="btn btn-primary">Send</button>
            </div>
        </EditForm>
    </div>
}

@code {
    [Parameter] public bool Visible { get; set; }
    [Parameter] public EventCallback OnClose { get; set; }
    [Parameter] public List<ChatMessage>? Messages { get; set; }

    private ChatMessage input = new() { Author = "You" };

    private async Task Send()
    {
        if (!string.IsNullOrWhiteSpace(input.Text))
        {
            Messages ??= new();
            Messages.Add(new ChatMessage { Author = "You", Text = input.Text });
            input = new ChatMessage { Author = "You" };
            await InvokeAsync(StateHasChanged);
        }
    }

    private Task OnCloseClicked() => OnClose.InvokeAsync();

    public class ChatMessage
    {
        public string Author { get; set; } = "";
        public string Text { get; set; } = "";
    }
}
```

**`Shared/ChatView.razor.css`**

```css
.chatview {
  position: fixed;
  right: 24px;
  bottom: 96px; /* leaves room for the FAB */
  width: min(360px, 92vw);
  max-height: 70vh;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 16px 40px rgba(0,0,0,.25);
  display: flex;
  flex-direction: column;
  overflow: hidden;
  z-index: 9998;
  animation: chat-slide-up .18s ease-out;
}

@keyframes chat-slide-up {
  from { transform: translateY(8px); opacity: 0; }
  to   { transform: translateY(0);   opacity: 1; }
}

.chatview__header {
  display: flex; justify-content: space-between; align-items: center;
  padding: 10px 12px; background: #f6f6f6; border-bottom: 1px solid #eee;
}

.chatview__close {
  border: none; background: transparent; font-size: 20px; cursor: pointer;
}

.chatview__body {
  padding: 10px 12px; overflow: auto; flex: 1;
}

.chatview__msg { margin-bottom: 10px; }
.chatview__msg-author { font-weight: 600; font-size: 12px; opacity: .7; }
.chatview__msg-text { font-size: 14px; }

.chatview__empty { opacity: .6; font-size: 14px; }

.chatview__input {
  display: flex; gap: 8px; padding: 10px 12px; border-top: 1px solid #eee;
}
```

---

# 3) Use them in a page

**`Pages/ChatDemo.razor`**

```razor
@page "/chat-demo"
@using YourApp.Shared

<h3>Chat Demo</h3>

<ChatView Visible="@isChatOpen"
          OnClose="CloseChat"
          Messages="@messages" />

<Fab AriaLabel="Open chat"
     Tooltip="Chat"
     Position="bottom-right"
     BadgeCount="@badge"
     IconSvg="@ChatIcon"
     OnClick="ToggleChat" />

@code {
    private bool isChatOpen;
    private int? badge = 3;
    private List<ChatView.ChatMessage> messages = new();

    private void ToggleChat()
    {
        isChatOpen = !isChatOpen;
        if (isChatOpen) badge = null; // clear badge when opened
    }

    private void CloseChat()
    {
        isChatOpen = false;
    }

    // Simple chat bubble SVG (24x24). Replace with your own if needed.
    private string ChatIcon => """
        <svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='currentColor' aria-hidden='true'>
          <path d='M4 4h16a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2H8l-4 3v-3H4a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2z'/>
        </svg>
    """;
}
```
