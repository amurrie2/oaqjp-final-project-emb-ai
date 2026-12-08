import requests

def emotion_detector(text_to_analyze):
    # URL for the Watson NLP Emotion Predict API
    url = 'https://sn-watson-emotion.labs.skills.network/v1/watson.runtime.nlp.v1/NlpService/EmotionPredict'

    # Define the headers for the emotion detection model
    headers = {
        "grpc-metadata-mm-model-id": "emotion_aggregated-workflow_lang_en_stock"
    }

    # Prepare the input text in JSON format
    input_json = {
        "raw_document": {
            "text": text_to_analyze
        }
    }

    # Send a POSt request to the Watson NLP API
    response = requests.post(url, json = input_json, headers = headers)

    # Return the response as text
    return response.text