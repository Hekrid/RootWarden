# RootWarden

What RootWarden stores, per community: its moderation settings, mutes, lockdowns, warnings and moderation cases, with the Root user ids of the members and moderators involved. When OmniRoot is in the same community, OmniRoot's moderation settings, running mutes and lockdowns are kept on the RootSuite relay, sealed (encrypted) so only the two apps in that community can read them, together with when each app last checked in. Cases RootWarden made while OmniRoot was offline pass through the relay the same way and are removed once OmniRoot has collected them.
