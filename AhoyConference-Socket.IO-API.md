# Description

The ahoyconference-node backend provides a Socket.IO based API for clients to participate in conferences.
A client can issue a request by using the "emit" method of a Socket.IO socket (after it has been connected).

# Requests

**1. "joinConferenceRequest"**

This request is used to join a conference room.

Parameters:
- `conferenceId`: String, the room name in a system with static room names or a dynamically created conference ID
- `password`: String, a password (if required to join the conference or gain moderator privileges), can be empty or NULL
- `name`: String, a name to display to other conference participants

**2. "publishStream"**

To publish its local media to the conference the client sends a "publishStream" request. It shall handle the following "publishSdpRequest" event sent by the backend to set up the actual WebRTC connection.

Parameters:
- `name`: String, a name describing the media stream, e.g. "camera" or "screen sharing"
- `audio`: Boolean, indicating if the stream contains audio or not
- `video`: Boolean, indicating if the stream contains video or not

**3. "unpublishStream"**

Parameters:
- `stream`: Object, containing a "name" String, identifying which stream to stop publishing

**4. "subscribeStream"**

To receive media data (audio and/or video) from another conference participant the client sends a "subscribeStream" request. It shall handle the following "subscribeSdpRequest" event sent by the backend to set up the actual WebRTC connection.

Parameters:
- `stream`: Object, containing a "uuid" String, identifying which stream to subscribe for
- `audio`: Boolean, wether to receive audio data for this stream
- `video`: Boolean, wether to receive video data for this stream

# Events

The backend will send events using the Socket.IO "emit" method. A client shall subscribe for the events listed below,
e.g. by registering a listener with the Socket.IO "on" method.

**1. "joinConferenceResponse"**

The result of a "joinConferenceRequest" is passed to the client with a "joinConferenceResponse" event.

Parameters:
- `success`, Boolean: indicating if joining the conference room was successful
- `memberList`: Object, a list of all conference participants (including the client itself)
- `member`: Object, the conference participant information of the client itself (to figure out which object it is in the memberList)
- `mode`: String, "conference" or "classroom"
- `options`: Object, 
- `locked`: Boolean, indicating if the room has been locked by a moderator, other moderators can still join a locked room
- `recording`: Number, the number of concurrent recordings running for this conference (started by one or more moderators)

**2. "publishSdpRequest"**

After the client has requested to publish its media, the backend will issue a "publishSdpRequest" to the client. The client shall process the included SDP offer and create a SDP answer which it will pass to the backend with a "publishSdpResponse" request.

Parameters:
- `sdp`: String, a SDP offer describing the media session to be fed into a RTCPeerConnection as the remote description
- `stream`: Object, containing a "uuid" String and "name" String, identifying the stream
- `turn`: Object, WebRTC TURN server configuration to be fed into the constructor of a RTCPeerConnection

**3. "subscribeSdpRequest"**

After the client has requested to receive media from another conference participant, the backend will issue a "subscribeSdpRequest" to the client. The client shall process the included SDP offer and create a SDP answer which it will pass to the backend with a "subscribeSdpResponse" request.


Parameters:
- `sdp`: String, a SDP offer describing the media session to be fed into a RTCPeerConnection as the remote description
- `endpointId`: String, identifying the RTP endpoint on the MediaEngine, needs to be passed back in the "subscribeSdpResponse" method
- `stream`:  Object, containing a "uuid" String and "name" String, identifying the stream
- `turn`: Object, WebRTC TURN server configuration to be fed into the constructor of a RTCPeerConnection

**4. "streamStatus"**

Parameters:
- `stream`:
- `active`:
- `member`:

**5. "conferenceStatus"**

Parameters:
- `locked`: Boolean, indicating wether the conference room has been locked
- `recordings`: Number, number of active recordings for this conference

**6. "chatMessage"**

Parameters:
- `msg`:

**7. "memberJoined"**

Parameters:
- `member`:

**8. "memberLeft"**
Parameters:
- `member`
