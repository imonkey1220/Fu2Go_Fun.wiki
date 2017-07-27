
  /**
     * Copyright 2016 Google Inc. All Rights Reserved.
     *
     * Licensed under the Apache License, Version 2.0 (the "License");
     * you may not use this file except in compliance with the License.
     * You may obtain a copy of the License at
     *
     *      http://www.apache.org/licenses/LICENSE-2.0
     *
     * Unless required by applicable law or agreed to in writing, software
     * distributed under the License is distributed on an "AS IS" BASIS,
     * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
     * See the License for the specific language governing permissions and
     * limitations under the License.
     */
    'use strict';

    const functions = require('firebase-functions');
    const admin = require('firebase-admin');
    const nodemailer = require('nodemailer');
    const gmailEmail = encodeURIComponent(functions.config().gmail.email);
    const gmailPassword = encodeURIComponent(functions.config().gmail.password);
    const mailTransport = nodemailer.createTransport(
    `smtps://${gmailEmail}:${gmailPassword}@smtp.gmail.com`);

    admin.initializeApp(functions.config().firebase);

exports.IIDPUSH= functions.database.ref('/SERVER/PUSHIID/{messageID}').onWrite(event => {
  const messageID = event.params.messageID;
  const deviceId = event.data.val().deviceId;
  const memberEmail = event.data.val().memberEmail;
  const message = event.data.val().message.body;
    IID_Push(memberEmail,message);
  });

exports.topicsPUSH= functions.database.ref('/SERVER/PUSHTopics/{messageID}').onWrite(event => {
  //    const messageID = event.params.messageID;
      const deviceId = event.data.val().deviceId;
      const message = event.data.val().message.body;
//      console.log(messageID);
//      console.log(deviceId);
  //    console.log(message);
    topics_Push(deviceId,message);

      });

/**
 * Get the Device Tokens for the given user.
 *
 */
function getDeviceTokens(memberEmail) {
 return admin.database().ref(`/USER/${memberEmail.replace(".","_")}/token`).once('value').then(snapshot=> {
    if (snapshot.exists()) {
      return snapshot.val();
    }
    return [];
   });
 }


/**
 * Sends a coupon code via FCM to the given user.
 */
function IID_Push(memberEmail,message) {
  // Fetching all the user's device tokens.
  return getDeviceTokens(memberEmail).then(token => {
    if (token.length > 0) {
      // Notification details.
      let payload = {
        "notification": {
          "title":"Fu2Go",
          "body": message,
          "sound": "default",
          "icon": "myicon",
          "badge": "5",
          "color": "#FF9900",
        }
      };

      return admin.messaging().sendToDevice(token, payload);
    }
  });
}

function topics_Push(topicsId,message) {
  // Notification details.
  let payload = {
    "notification": {
      "title": "Fu2Go",
      "body": message,
      "sound": "default",
      "icon": "myicon",
      "badge": "5",
      "color": "#FF9900",
      }
  };
   return admin.messaging().sendToTopic(topicsId, payload);
}

exports.emailPUSH = functions.database.ref('/SERVER/EMAIL/{messageID}').onWrite(event => {
  const email = event.data.val().memberEmail;
  const message = event.data.val().message;
  sendEmail(email, message);
  });

// Sends a welcome email to the given user.
function sendEmail(email, message) {
  const mailOptions = {
    from: '"Fu2Go"<noreply@firebase.com>',
    to: email
  };
  // The user unsubscribed to the newsletter.
  mailOptions.subject = `Fu2Go通知`;
  mailOptions.text = message;
  return mailTransport.sendMail(mailOptions).then(() => {
    console.log('New welcome email sent to:', email);
  });
}
