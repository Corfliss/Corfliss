
## Name's Dito, AKA Corfliss, legit human.

### Who am I?
* 👹 I actually an eternal masochist ready to rip and tear until it is done.
* 📚 I just love to learn more about mathematics, philosophy, computer science, and psychology.

### What I Do?
* 🎮 Developing NULLWIDE, a boomer-shooter FPS with color switch and wide perspective mechanics in psychological horror theme.
* 🎖️ Competitive Programming that I learned mostly from Codewars.
* 🟰 Preparing my mathematics olympiad training material.
* ▶️ Managing Instagram teaching project posts, play(on).
* 📘 Learning by Conceptual Notes on the personal note.
* 🗄️ Archiving oroject that I did in the past (game development).

### How to reach me:
* Instagram: @corfliss
* Threads: @corfliss
* Discord: Corfliss
* LinkedIn: Fauzan Hanandito

---

```python
#################################################
#         === Corfliss/README.md ===            #
#                                               #
# Pretend that I execute myself, in a good way, #
# and don't even think about the other meaning. #
# Muehehehehheheheheh!!!                        #
#                                               #
#################################################

# And of course pretend I am importing markdown here
# Doo de doo de doo... me import markdown beep boop
import markdown

class Love:
    """
    print(README) ahh moment like hell
    And yes, I've been in sh-t so much, 
    I love to conquer it over and over again, 
    b-tch!
    """

    # Standard init, yes
    def __init__(self, intro):
        self.intro = intro

    # Allow us to introduce ourselves
    def introduce(self, intro_input):
        print("Intro:", intro)

    # Scanning... what am I, Terminator?
    def scan(self, profile_input, mind_input):
        print("Profile:", profile_input)
        print("Mind:", mind_input)

    # As Mili says: 
    # Execution, execution, execution, execution
    # Execution, execution, execution, execution
    # Execution, execution, execution, execution
    # Ein, dos, trois, 네, fem, 六, execution
    def execute():
        introduce()
        scan()
        

# intro: 6 words, no compromise, nobody questions, and all think so"
intro = "Name's Dito, AKA Corfliss, legit human."

# TODO: fill the markdown after this
# profile: 
profile = {"patient": "masochist", "learn": ["mth", "phl", "csc", "psy"]}
mind = [
    "nullwide-dev",
    "comp-prog",
    "olymp-train",
    "do.play.on",
    "conceptual-notes",
    "archives",
]

Love.write(intro)
Love.scan(profile, mind)

if __name__ == "__main__":
    Love.execute()

===================================================================================

#################################################
#         === Corfliss/README.md ===            #
#                                               #
# Pretend that I execute myself, in a good way, #
# and don't even think about the other meaning. #
# Muehehehehheheheheh!!!                        #
#                                               #
#################################################

# And of course pretend I am importing markdown here
# Doo de doo de doo... me import markdown beep boop
import markdown

class Love:
        """
        print(README) ahh moment like hell
        And yes, I've been in sh-t so much, 
        I love to conquer it over and over again, 
        b-tch!
        """

    # Standard init, yes
    def __init__(self, intro, profile, mind, contact):
        self.intro = intro
        self.profile = profile
        self.mind = mind
        self.contact = contact

    # Allow us to introduce ourselves
    def introduce(self):
        print("Intro:", self.intro)

    # Scanning... what am I, Terminator?
    def scan(self):
        print("Profile:", self.profile)
        print("Mind:", self.mind)

    # Mark it down!
    def to_markdown(self):
        lines = [f"## {self.intro}"]
        lines.append("")
        lines.append("### Who am I?")
        lines.append("")
        lines.append(f"* 👹 {self.profile['patient']}")
        lines.append("* 📚 " + ", ".join(self.profile["learn"]))
        lines.append("")
        lines.append("### What I Do?")
        lines.append("")
        for item in self.mind:
            lines.append(f"* {item}")
        lines.append("")
        lines.append("### How to reach me:")
        for platform, handle in self.contact.items():
            lines.append(f"* {platform}: {handle}")
        return "\n".join(lines)

    # As Mili says: 
    # Execution, execution, execution, execution
    # Execution, execution, execution, execution
    # Execution, execution, execution, execution
    # Ein, dos, trois, 네, fem, 六, execution
    def execute(self):
        self.introduce()
        self.scan()
        md = self.to_markdown()
        print(markdown.markdown(md))


# Here is the list of things I have in mind
intro = "Name's Dito, AKA Corfliss, legit human."
profile = {
    "patient": "I actually an eternal masochist ready to rip and tear until it is done.", 
    "learn": ["I just love to learn more about", "mathematics", "philosophy", "computer science", "and psychology"]
    }
mind = [
    "🎮 Developing NULLWIDE, a boomer-shooter FPS with color switch and wide perspective mechanics in psychological horror theme.",
    "🎖️ Competitive Programming that I learned mostly from Codewars.",
    "🟰 Preparing my mathematics olympiad training material.",
    "▶️ Managing Instagram teaching project posts, play(on).",
    "📘 Learning by Conceptual Notes on the personal note.",
    "🗄️ Archiving oroject that I did in the past (game development).",
]
contact = {
    "Instagram": "@corfliss",
    "Threads": "@corfliss",
    "Discord": "Corfliss",
    "LinkedIn": "Fauzan Hanandito",
}

# Done, run it
love = Love(intro, profile, mind, contact)

# TADAAA!!!
if __name__ == "__main__":
    love.execute()
```

<!---
Corfliss/Corfliss is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
