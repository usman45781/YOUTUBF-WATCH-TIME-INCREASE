# YOUTUBF-WATCH-TIME-INCREASE
# auto_chapters.py
# Input: transcript (list of tuples: (start_seconds, text))
# Output: description-ready chapters string

from math import floor

def secs_to_timestamp(s):
    m = int(s // 60)
    sec = int(s % 60)
    return f"{m}:{sec:02d}"

def generate_chapters(transcript, min_segment_seconds=90, min_words=3):
    """
    transcript: list of (start_seconds, text) sorted ascending
    min_segment_seconds: target seconds per chapter
    """
    chapters = []
    if not transcript:
        return ""

    current_start = transcript[0][0]
    current_text = transcript[0][1].split()
    for i in range(1, len(transcript)):
        t, txt = transcript[i]
        words = txt.split()
        current_text += words
        # decide to cut if reached duration or enough words
        if (t - current_start) >= min_segment_seconds or len(current_text) >= 40:
            # take first 6 meaningful words as title
            title_words = [w for w in current_text if len(w) > 2][:6]
            title = " ".join(title_words) if title_words else "Next section"
            chapters.append((current_start, title))
            current_start = t
            current_text = []

    # final chapter
    title_words = [w for w in current_text if len(w) > 2][:6]
    title = " ".join(title_words) if title_words else "Conclusion"
    chapters.append((current_start, title))

    # format to description lines
    lines = [f"{secs_to_timestamp(int(s))} — {t}" for s, t in chapters]
    return "\n".join(lines)


# Example usage:
if __name__ == "__main__":
    # sample minimal transcript
    transcript = [
        (0, "Intro and motivation"),
        (30, "Project setup and install packages"),
        (130, "Create main app and router"),
        (260, "Implement authentication and form"),
        (420, "Testing and wrap up")
    ]
    print(generate_chapters(transcript, min_segment_seconds=90))
