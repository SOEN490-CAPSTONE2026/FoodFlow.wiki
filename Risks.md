# Risks

## Release 1

The biggest risk in our project would be having low delivery quality, whether that be coordination failures between donor and receiver or race conditions. Precautions have been taken in implementation to counteract these situations as much as possible to eliminate the risk of low quality deliveries, ensuring that the donation process is smooth for both sides. 

For scheduling surplus posts, the SurplusPostSchedulerService contains important features that let us track the post status. A 6-digit OTP code is generated for every post so that only authorized pickups occur:

```
 private String generateOtpCode() {
        int otp = 100000 + random.nextInt(900000); // 6-digit number
        return String.valueOf(otp);
    }
```
Logic which updates posts that are ready to pickup and also marks posts as NOT_COMPLETED that were scheduled for pickup but not picked up is also present, and was implemented in issue #42 (Audit Logging) in the same class. Race conditions are dealt with in the ClaimService.java class where a post cannot be claimed if it already exists:

```
@Transactional
    public ClaimResponse claimSurplusPost(ClaimRequest request, User receiver) {
        // Fetch and lock the surplus post to prevent concurrent claims
        SurplusPost surplusPost = surplusPostRepository.findById(request.getSurplusPostId())
            .orElseThrow(() -> new RuntimeException("Surplus post not found"));

        if (surplusPost.getStatus() != PostStatus.AVAILABLE &&
            surplusPost.getStatus() != PostStatus.READY_FOR_PICKUP) {
            throw new RuntimeException("This post is no longer available for claiming");
        }

        // Check if already claimed (race condition prevention)
        if (claimRepository.existsBySurplusPostIdAndStatus(
                surplusPost.getId(), ClaimStatus.ACTIVE)) {
            throw new RuntimeException("This post has already been claimed");
        }
```
Atomic updates are made so that posts are changed from AVAILABLE to CLAIMED within the same transaction, in the same function, claimSurplusPost. These additions were made in issue #72, for US 8.1 - Update Donation Status.

These changes minimize our biggest risk, which is having low quality deliveries which could be claims with coordination problems or race conditions.

## Release 2

The biggest risks identified in this release involved power imbalances between donors and receivers, the possible issue of donation monopolization by receiver companies that are more tech-savvy or advanced, and the possibility of our verification system excluding real but informal receiver companies from being able to receive food. Many features added in Release 2 deal with these issues to minimize them so that their impact is minimal on our product.

Power imbalances are dealt with using the admin system we have implemented in our software. These can cause receivers to become desperate in what donations they decide to take, which would give donors too much power when deciding what to donate and what not to. The risk of receiving and accepting old, rotten, or unsafe food can easily be developed with this problem. The solution implemented in this release was the admin system with the report functionality. Receivers can report donors, and each report is manually handled by an admin user that can decide on the consequences. This would give more power back to the receivers so that donors are held accountable for all donations that they offer. User Story 10.1 was where the Admin Control Panel was created, and 10.2 was created to manage donations from the admin panel, while the report system was made in 10.3. These are issues #218, #219, and #220 respectively. Another feature mitigating this risk is the feedback feature. This feature allows donors to build up reputation on the website so that people avoid bad donors and gravitate towards better ones. The function that is pertinent in regards to this is:
```
        @Transactional(readOnly = true)
    public UserRatingDTO getUserRating(User user) {
        UserRatingDTO userRating = new UserRatingDTO();
        userRating.setUserId(user.getId());
        userRating.setUserName(getUserDisplayName(user));

        // Get average rating and total reviews
        Double averageRating = feedbackRepository.getAverageRatingForUser(user);
        Long totalReviews = feedbackRepository.getTotalReviewsForUser(user);

        userRating.setAverageRating(averageRating != null ? Math.round(averageRating * 10.0) / 10.0 : 0.0);
        userRating.setTotalReviews(totalReviews != null ? totalReviews.intValue() : 0);

        // Get rating distribution
        List<Object[]> distribution = feedbackRepository.getRatingDistributionForUser(user);
        Map<Integer, Integer> ratingCounts = new HashMap<>();

        for (Object[] row : distribution) {
            Integer rating = (Integer) row[0];
            Long count = (Long) row[1];
            ratingCounts.put(rating, count.intValue());
        }

        userRating.setFiveStarCount(ratingCounts.getOrDefault(5, 0));
        userRating.setFourStarCount(ratingCounts.getOrDefault(4, 0));
        userRating.setThreeStarCount(ratingCounts.getOrDefault(3, 0));
        userRating.setTwoStarCount(ratingCounts.getOrDefault(2, 0));
        userRating.setOneStarCount(ratingCounts.getOrDefault(1, 0));

        return userRating;
    }
    }
```
in FeedbackService.java which aggregates all the reviews for a user. Users which have lower than a certain average rating (<2.0 with 3+ reviews) will (in release 3) have alerts sent to admins to know that there may be a bad actor.

The second risk, donation monopolization, is dealt with by having user verification in our admin system. The issue in more detail is that a receiver company could start hoarding donations to themselves because they may be faster or have an automated way to claim donations. We already had implemented a capacity amount set by the organization themselves in order to limit the donations they can receive, however, this amount can be changed. The admin system that was added in Issue #218, US 10.1 - View and Manage All Users, lets admins deactivate and approve accounts, which means that accounts that may engage in malicious behavior such as the above will not be permitted to do so going forward. This issue could also be dealt with without the need of manual intervention by having capacities limited to a certain variable amount for each organization, but this assignment could become arbitrary and a problem later on.

The deactivation functionality is in AdminUserService.java:

```
    @Transactional
    public AdminUserResponse deactivateUser(Long userId, String adminNotes, Long adminId) {
        log.info("Deactivating user {} by admin {}", userId, adminId);
        
        User user = userRepository.findById(userId)
                .orElseThrow(() -> new RuntimeException("User not found with id: " + userId));

        if (user.getRole() == UserRole.ADMIN) {
            log.warn("Attempt to deactivate admin user {} blocked", userId);
            throw new RuntimeException("Cannot deactivate admin users");
        }

        if (user.getAccountStatus() == AccountStatus.DEACTIVATED) {
            log.warn("User {} is already deactivated", userId);
            throw new RuntimeException("User is already deactivated");
        }

        user.setAccountStatus(AccountStatus.DEACTIVATED);
        user.setAdminNotes(adminNotes);
        user.setDeactivatedAt(LocalDateTime.now());
        user.setDeactivatedBy(adminId);

        User savedUser = userRepository.save(user);
        log.info("User {} successfully deactivated", userId);

        return convertToAdminUserResponse(savedUser);
    }
```

In the login method in AuthService.java:

```
if (user.getAccountStatus() == AccountStatus.DEACTIVATED) {
                    log.warn("Login failed: Account deactivated for user: {}", request.getEmail());
                    metricsService.incrementAuthFailure("account_deactivated");
                    throw new RuntimeException("Your account has been deactivated. Please contact support for assistance.");
            }
```

The final risk was that our verification system might exclude companies that may be newer or have more informal systems, but be real companies that need help in terms of donations. This is dealt with the same way as the last issue (more precisely, in issue #218, US 10.1 - View and Manage All Users), which is that admins have the final say in terms of what accounts are allowed to operate or not; contact information is entered for each organization, so the admin can manually verify if companies that may seem strange or are unknown are genuine organizations trying to get support.

## Release 3

The biggest risk in Release 3 was payment fraud and possible unauthorized financial transactions occurring, introduced by the new monetary donation system. This is the only system in the software that deals with real money, and so is the riskiest one to date. Many layers of security have been implemented to reduce risks relating to this system.

The Stripe webhook handler has signature verification and idempotency checks, which prevent fraudulent payment status updates (for example, with duplicate requests and such). In StripeWebhookController.java:

```
@PostMapping("/stripe")
public ResponseEntity<String> handleStripeWebhook(
        @RequestBody String payload,
        @RequestHeader("Stripe-Signature") String sigHeader) {
    try {
        // Verify webhook signature
        Event event = Webhook.constructEvent(payload, sigHeader, webhookSecret);
        
        // Check for duplicate events (idempotency)
        if (webhookEventRepository.existsByStripeEventId(event.getId())) {
            log.info("Duplicate webhook event ignored: {}", event.getId());
            return ResponseEntity.ok("Duplicate event");
        }
```

With this code, there can't be any spoofing of payment success webhooks nor using of old webhooks. Webhooks are verified cryptographically, duplicate events rejected. This functionality was added in Issue #435, US 23.1 - Payment Processing Infrastructure.

Refund abuse is prevented by ensuring different qualities of the refund request before it goes through to ensure it's valid. Only pending refunds can be processed, refund amounts cannot exceed the original payment that was made, and manual admin approval is required for all refunds. In RefundService.java:

```
@Transactional
public RefundResponse approveRefund(Long refundId, User adminUser, String adminNotes) {
    Refund refund = refundRepository.findById(refundId)
        .orElseThrow(() -> new RuntimeException("Refund not found"));

    if (refund.getStatus() != RefundStatus.PENDING) {
        throw new RuntimeException("Only pending refund requests can be approved");
    }

    Payment payment = refund.getPayment();
    if (refund.getAmount().compareTo(getRemainingRefundableAmount(payment, refundId, false)) > 0) {
        throw new RuntimeException("Refund amount cannot exceed payment amount");
    }
```

This functionality was added in Issue #435, US 23.1 - Payment Processing Infrastructure and slightly modified in Issue #192 - UI Enhancement - Frontend Team.

Finally, for payments, authorization and access control is present. The following line is present and appears multiple times in both PaymentService.java and RefundService.java, checking if the person sending the request is the true owner, and rejecting the request if not:

```
if (!payment.getOrganization().getId().equals(user.getOrganization().getId())) {
    throw new RuntimeException("Unauthorized access to payment");
}
```

We also started using many external APIs this release, which make it so that service outages could disrupt the software's flows. We have implemented graceful degradation to minimize their impact, such as there being asynchronous calendar syncing with calendar sync failures not blocking donation claims:

```
@Async
public void syncUserPendingEventsAsync(User user) {
    logger.info("🔄 [ASYNC] Starting calendar sync for user {}...", user.getId());
    try {
        syncUserPendingEvents(user);
        logger.info("✅ [ASYNC] Calendar sync completed for user {}", user.getId());
    } catch (Exception e) {
        logger.error("❌ [ASYNC] Error syncing calendar for user {}", user.getId(), e);
    }
}
```
Async runs calendar operations in background threads. If the API is down, the claim will succeed but the calendar won't create an event for it, with no other drawbacks. This functionality was added in Issue #364, US 15.4 - Calendar Integration for Donor and Receiver.

Finally, to prevent race conditions between async operations and database commits, we have TransactionSynchronization used in ClaimService.java: 

```
if (TransactionSynchronizationManager.isSynchronizationActive()) {
    TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
        @Override
        public void afterCommit() {
            logger.info("🚀 Triggering async calendar sync for user {} (after commit)", user.getId());
            calendarSyncService.syncUserPendingEventsAsync(user);
        }
    });
}
```
Using this, the calendar only syncs after a claim transaction is committed, which makes it impossible to have a bug where async threads query uncommitted data. This feature was also added in Issue #364, US 15.4 - Calendar Integration for Donor and Receiver.

Finally, in EmailService.java, email failures for non-critical notifications are caught without throwing exceptions, with donation flows continuing even if the Brevo email service is unavailable: 

```
} catch (ApiException ex) {
            log.error("Error sending new message notification to: {}", toEmail, ex);
        }
```
This was added for Issue #223, US 15.2 - Optional Email/SMS Notifications.