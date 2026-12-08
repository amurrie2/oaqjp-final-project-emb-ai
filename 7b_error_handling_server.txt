from flask import Flask, render_template, request
from EmotionDetection import emotion_detector

# Initialize the Flask application
app = Flask(__name__)

@app.route("/emotionDetector")
def emotion_detector_route():
    # Retrieve the text entered by the user
    text_to_analyze = request.args.get("textToAnalyze")

    # Call the emotion detection funciton
    response = emotion_detector(text_to_analyze)

    # Handle invalid text input
    if response["dominant_emotion"] is None:
        return "Invalid text! Please try again!"

    # Extract the emotion scores
    anger = response["anger"]
    disgust = response["disgust"]
    fear = response["fear"]
    joy = response["joy"]
    sadness = response["sadness"]
    dominant_emotion = response["dominant_emotion"]

    # Return the formatted emotion detection results
    return (
        f"For the given statement, the system response is "
        f"'anger': {anger}, 'disgust': {disgust},"
        f"'fear': {fear}, 'joy': {joy} and "
        f"'sadness': {sadness}. "
        f"The dominant emotion is <b>{dominant_emotion}</b>."
    )

@app.route("/")
def render_index_page():
    # Render the application's homepage
    return render_template("index.html")

# Run the Flask server on port 5000
if __name__ == "__main__":
    app.run(host = "0.0.0.0", port = 5000)