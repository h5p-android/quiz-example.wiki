One Android library for "H5P.Question"(web javascript library https://github.com/h5p/h5p-question) so that it can be uploaded to jCenter https://bintray.com/

One Android library for "H5P.MultiChoice"(web javascript library https://github.com/h5p/h5p-multi-choice) so that it can be uploaded to jCenter https://bintray.com/

Another Android library for "H5P.TrueFalse"(web javascript library https://github.com/h5p/h5p-true-false) so that it can be uploaded to jCenter


Sample quiz app which imports these 2 libraries and parse JSON from https://pastebin.com/raw/gg8wQ5wa and display each question using the functions in the library

# Usage
something like 

MultiChoice question = new MultiChoice(context, multiQuestionJSON);

TrueFalse question = new TrueFalse(context, truefalseQuestionJSON);
## functions that are common between https://github.com/h5p/h5p-multi-choice/blob/master/js/multichoice.js and https://github.com/h5p/h5p-true-false/blob/master/scripts/h5p-true-false.js
checkAnswer

getTitle

getScore

### getAnswerGiven https://github.com/h5p/h5p-multi-choice/blob/master/js/multichoice.js#L1087
/**
   * Check if user has given an answer.
   *
   * @param {boolean} [ignoreCheck] Ignore returning true from pressing "check-answer" button.
   * @return {boolean} True if answer is given
   */
### getMaxScore  https://github.com/h5p/h5p-true-false/blob/master/scripts/h5p-true-false.js#L377
/**
     * Used for contracts.
     * Checks the maximum score for this task.
     *
     * @method getMaxScore
     * @public
     * @returns {Number} The maximum score.
     */

# Web javascript library
https://github.com/h5p/h5p-multi-choice/blob/master/js/multichoice.js
## Events provided:
h5pQuestionAnswered: Triggered when a question has been answered.

# multiQuestionJSON
```json
{
  "params": {
    "media": {
      "params": {
        "contentName": "Image",
        "alt": "question 1 image alt",
        "file": {
          "path": "https://cdn.pixabay.com/photo/2012/04/03/15/02/apple-25235_640.png",
          "mime": "image/png",
          "copyright": {
            "license": "U"
          },
          "width": 609,
          "height": 640
        }
      },
      "library": "H5P.Image 1.0",
      "subContentId": "49d9e8a2-eeb5-4a07-82fb-495c356071d4"
    },
    "answers": [
      {
        "correct": false,
        "tipsAndFeedback": {
          "tip": "<p>black apples don't exist</p>\n",
          "chosenFeedback": "<div>I haven't seen a black apple</div>\n",
          "notChosenFeedback": ""
        },
        "text": "<div>black</div>\n"
      },
      {
        "correct": true,
        "tipsAndFeedback": {
          "tip": "<p>red apples exist</p>\n",
          "chosenFeedback": "",
          "notChosenFeedback": ""
        },
        "text": "<div>red</div>\n"
      },
      {
        "correct": false,
        "tipsAndFeedback": {
          "tip": "<p>purple apples don't exist</p>\n",
          "chosenFeedback": "<div>I haven't seen a purple apple</div>\n",
          "notChosenFeedback": ""
        },
        "text": "<div>purple</div>\n"
      }
    ],
    "overallFeedback": [
      {
        "from": 0,
        "to": 40,
        "feedback": "Try again!"
      },
      {
        "from": 41,
        "to": 80,
        "feedback": "Good job!"
      },
      {
        "from": 81,
        "to": 100,
        "feedback": "Excellent!"
      }
    ],
    "UI": {
      "checkAnswerButton": "Check",
      "showSolutionButton": "Show solution",
      "tryAgainButton": "Retry",
      "tipsLabel": "Show tip",
      "scoreBarLabel": "You got :num out of :total points",
      "tipAvailable": "Tip available",
      "feedbackAvailable": "Feedback available",
      "readFeedback": "Read feedback",
      "wrongAnswer": "Wrong answer",
      "correctAnswer": "Correct answer",
      "shouldCheck": "Should have been checked",
      "shouldNotCheck": "Should not have been checked",
      "noInput": "Please answer before viewing the solution"
    },
    "behaviour": {
      "enableRetry": true,
      "enableSolutionsButton": true,
      "enableCheckButton": true,
      "type": "single",
      "singlePoint": true,
      "randomAnswers": true,
      "showSolutionsRequiresInput": true,
      "disableImageZooming": true,
      "confirmCheckDialog": false,
      "confirmRetryDialog": false,
      "autoCheck": false,
      "passPercentage": 100,
      "showScorePoints": true
    },
    "confirmCheck": {
      "header": "Finish ?",
      "body": "Are you sure you wish to finish ?",
      "cancelLabel": "Cancel",
      "confirmLabel": "Finish"
    },
    "confirmRetry": {
      "header": "Retry ?",
      "body": "Are you sure you wish to retry ?",
      "cancelLabel": "Cancel",
      "confirmLabel": "Confirm"
    },
    "question": "<p>What is the color of apple?</p>\n"
  },
  "library": "H5P.MultiChoice 1.10",
  "subContentId": "cbe7b70b-7d01-431f-af49-691360515a02"
}
```
# truefalseQuestionJSON
```json
{
  "params": {
    "media": {
      "params": {
        "contentName": "Image",
        "file": {
          "path": "https://cdn.pixabay.com/photo/2012/04/03/15/02/apple-25235_640.png",
          "mime": "image/png",
          "copyright": {
            "license": "U"
          },
          "width": 609,
          "height": 640
        },
        "alt": "apple question"
      },
      "library": "H5P.Image 1.0",
      "subContentId": "019747d0-9daf-4916-a78c-058a284c3b44"
    },
    "correct": "true",
    "l10n": {
      "trueText": "True",
      "falseText": "False",
      "score": "You got @score of @total points",
      "checkAnswer": "Check",
      "showSolutionButton": "Show solution",
      "tryAgain": "Retry",
      "wrongAnswerMessage": "Wrong answer",
      "correctAnswerMessage": "Correct answer",
      "scoreBarLabel": "You got :num out of :total points"
    },
    "behaviour": {
      "enableRetry": true,
      "enableSolutionsButton": true,
      "enableCheckButton": true,
      "disableImageZooming": true,
      "confirmCheckDialog": false,
      "confirmRetryDialog": false,
      "autoCheck": false,
      "feedbackOnCorrect": "Good job on True/false!",
      "feedbackOnWrong": "try again for True/false!"
    },
    "confirmCheck": {
      "header": "Finish ?",
      "body": "Are you sure you wish to finish ?",
      "cancelLabel": "Cancel",
      "confirmLabel": "Finish"
    },
    "confirmRetry": {
      "header": "Retry ?",
      "body": "Are you sure you wish to retry ?",
      "cancelLabel": "Cancel",
      "confirmLabel": "Confirm"
    },
    "question": "<p>Is apple red in color</p>\n"
  },
  "library": "H5P.TrueFalse 1.2",
  "subContentId": "1358f201-e526-4104-ad73-9159a43dc9ab"
}
```