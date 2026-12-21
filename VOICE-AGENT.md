# Voice receptionist (ElevenLabs)

The site embeds an ElevenLabs Conversational AI widget at the end of `index.html`:

```html
<elevenlabs-convai agent-id="agent_0101mac2yp64e0f8vxwdnxksek38"></elevenlabs-convai>
<script src="https://unpkg.com/@elevenlabs/convai-widget-embed" async></script>
```

## Agent settings

| Setting | Value |
| --- | --- |
| Name | Viha Nutrition Receptionist |
| Voice | Shivani, a woman's voice, used for English, Hindi and Telugu |
| Voice model | `eleven_v4_turbo` |
| Languages | English, Hindi (`hi`), Telugu (`te`), each with its own first message |
| Language detection | On, with Hinglish mode |
| Language model | `deepseek-v41-flash` |
| Access | No sign-in and no allow-list (fine for a demo) |
| Widget | Compact, green button `#2f5d2a`, orb avatar, text "Need help? / Start a call" |

## Behaviour rules in the prompt

- Answers only from the clinic facts: location, hours, programmes, how booking works.
- **Never quotes a price.** It says the doctor confirms the fee.
- Repeats the caller's phone number back digit by digit.
- Never invents facts.
- Emergencies: tell the caller to go to a hospital or call 108.
- The team confirms bookings by phone or WhatsApp.

## Before going live

- Restrict the agent to your domain with an allow-list.
- Set a usage limit on the ElevenLabs account.
- Test each language yourself, especially Telugu pronunciation.
